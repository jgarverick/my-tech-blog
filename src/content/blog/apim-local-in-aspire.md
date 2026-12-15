---
title: "Run Azure API Management Locally in Aspire with apim-local"
description: "The ApimLocal.Aspire.Hosting package adds the apim-local gateway to an Aspire AppHost, wires its backends to your services, and traces every policy in the Aspire dashboard."
pubDate: "2026-12-14"
updatedDate: "2026-12-14"
tags: ["Azure API Management", "APIOps", ".NET", "Aspire", "OpenTelemetry"]
draft: false
---
A few days ago, I [wrote about apim-local](/blog/apim-local-azure-api-management-local/), a local gateway that runs your Azure API Management policies against APIOps artifacts without a round trip to Azure. The gateway works well on its own, but most of the APIs I build sit inside a larger application, and these days that application usually runs under [Aspire](https://aspire.dev). That raises an obvious question: if Aspire can start my services, wire their endpoints together, and show me every request in one dashboard, why does the API Management layer in front of those services still have to live somewhere else?

As of [v1.2.0](https://github.com/jgarverick/apim-local/releases/tag/v1.2.0), it doesn't. The new [`ApimLocal.Aspire.Hosting`](https://www.nuget.org/packages/ApimLocal.Aspire.Hosting) package adds the gateway to an AppHost as a resource of its own, points its backends at the services Aspire runs, and sends its traces, metrics, and logs to the Aspire dashboard next to everything else. In this post, I'll walk through adding the gateway to an AppHost, following a request through its policies in the dashboard, validating your artifacts before a deployment, and doing all of it from a TypeScript AppHost.

> **Why not Microsoft's integration?** Aspire has its own [API Management integration](https://www.nuget.org/packages/Aspire.Hosting.Azure.ApiManagement), still in preview, which models an APIM instance and provisions it in Azure. It doesn't run API Management during a local `aspire run`, so the policies in front of your services don't execute until you deploy. `apim-local` fills that gap for the inner loop; the two are complementary, and I'll come back to how they'll fit together at the end.

## Adding the gateway to an AppHost

The package works the way most Aspire hosting integrations do: you add a resource, configure it with a handful of `With*` methods, and reference it from the resources that need it. Start by adding the package to your AppHost:

```bash
dotnet add package ApimLocal.Aspire.Hosting
```

From there, the gateway needs three things: the APIOps artifacts it should run, the services its backends point at, and the subscriptions its callers use. The [sample in the repository](https://github.com/jgarverick/apim-local/tree/main/samples/aspire-apim-local) puts a small Catalog API behind the gateway, and its AppHost looks like the following:

```csharp
var catalog = builder.AddDotnetProject("catalog", "../Catalog/Catalog.csproj");
var key = builder.AddParameter("apim-key", secret: true);

var apim = builder.AddApimLocal("apim")
    .WithArtifacts("../apiops/artifacts")
    .WithBackend("catalog-backend", catalog)
    .WithSubscription("local-dev", key, scope: "all");

builder.AddDotnetProject("storefront", "../Storefront/Storefront.csproj")
    .WithReference(apim, subscription: "local-dev")
    .WaitFor(apim);
```

It's important to note what isn't in that code. The Catalog API's policies, operations, and `catalog-backend` backend all come from the same artifacts that deploy it to Azure, so nothing about the API itself gets redefined in C#. `WithBackend` only tells the gateway that, locally, `catalog-backend` means whatever address Aspire gives the Catalog project. The Storefront, in turn, calls `http://apim/catalog/items` through service discovery, and its `WithReference` call hands it the subscription key as `APIM__SUBSCRIPTION_KEY`, so it calls the gateway the same way it would call API Management in Azure.

A few details shape how the integration behaves:

- **Three ways to run the gateway.** `AddApimLocal` runs the container image, tagged with the package's own version so the two never drift apart. If you don't have a container runtime, or you want the fastest debugger attach, `AddApimLocalTool` runs the `apim-local` .NET tool instead, and `AddApimLocalProject` runs a local copy of the gateway project for anyone working on apim-local itself.
- **Settings layer over your local file.** Backends, API service URLs, named values, and subscriptions from the AppHost reach the gateway as `ApimLocal__*` environment variables, which it layers over `apim-local.yaml` entry by entry. A team can keep its settings file for running the gateway on its own, and let the AppHost override only what Aspire runs. Secret parameters only ever reach the gateway through its environment, never a file.
- **One package, two versions of Aspire.** The package builds against Aspire 13.6, so it works in AppHosts on 13.6 and later, and the sample and its tests run on [Aspire 17](https://aspire.dev), which shipped last month.

## Following a request through the dashboard

Running the gateway inside Aspire is only half of the story; the other half is being able to see what it actually does with a request. Since [v1.1.0](https://github.com/jgarverick/apim-local/releases/tag/v1.1.0), the gateway emits OpenTelemetry traces, metrics, and logs, and the hosting package points them at the Aspire dashboard. Every request gets a span for each policy section that runs, and a span for each policy statement inside it, tagged with the policy's name, its section, and the file and line it came from. The gateway also passes `traceparent` along to the backend, so the services on either side of it land in the same trace.

![The Aspire dashboard's trace view for one Storefront request: the Storefront's GET, then the gateway's inbound, backend, and outbound sections with each policy statement nested inside them, and the Catalog's GET /items under forward-request](/images/blog/apim-local-in-aspire/aspire-dashboard-trace.png)

_Figure 1 – One Storefront request in the Aspire dashboard, with each of the gateway's policy statements between the Storefront's call and the Catalog's handler_

Why does that matter? When a request comes back with the wrong status or a missing header, the question is almost always which policy did it, and the trace answers that without a single breakpoint. A statement that throws, including a policy expression, marks its span as an error and records the exception on it, so a failing `set-variable` stands out in the waterfall rather than hiding in a log.

The gateway shows up in the dashboard in a few other ways, too:

- **Health:** the gateway reports unhealthy until its configuration loads, and degraded while the last reload failed. Resources that call `WaitFor(apim)` don't start until it's ready, which saves the Storefront from a burst of failed calls at startup.
- **Commands:** **Reload configuration** reloads the artifacts and reports the first load error with its file and line, and **Reset rate limits** clears every counter. Because these are ordinary Aspire resource commands, the Aspire CLI can run them as well, with `aspire resource apim apim-local-reload`.
- **Metrics and logs:** request, policy, and reload metrics come through alongside the standard ASP.NET Core ones, and the `emit-metric` and `log-to-eventhub` policies now write a real counter and a log record instead of being skipped.
- **The control surface:** a **Control surface** link opens the gateway's own page for request traces and effective policies, already signed in with the management key the AppHost generates for each run.

> **Not using Aspire?** None of the telemetry depends on it. Set `OTEL_EXPORTER_OTLP_ENDPOINT` when you start the gateway, and the same traces, metrics, and logs go to Jaeger or any other OTLP collector. The [telemetry docs](https://github.com/jgarverick/apim-local/blob/main/docs/telemetry.md) list every span attribute and metric.

## Validating before you deploy

A policy expression with a typo is one of the more frustrating ways for an APIM deployment to fail, because nothing complains until the deployment reaches Azure, or worse, until the first request hits the broken operation. The gateway already compiles every `@(...)` and `@{...}` expression when it loads, so v1.1.0 added an `apim-local validate` command that does exactly that and then exits, without listening on a port:

```bash
apim-local validate --artifacts apimartifacts --settings apim-local.yaml
```

Each problem prints with its file and line, the command exits with `1` on any error, and on GitHub Actions it also writes an annotation, so the error shows up on the pull request's changed lines. That makes it a natural gate in an APIOps pipeline, right before the publisher runs.

The hosting package carries the same check into Aspire's deployment pipeline. It adds an `apim-local-validate` step that `aspire deploy` runs first, and that you can run on its own:

```bash
aspire do apim-local-validate
```

The step validates each gateway the way that gateway runs, whether that's the container image, the .NET tool, or the project, so the check matches what you ran locally. Break an expression in the sample's Catalog policy, and the pipeline stops with the same message you'd get from the gateway itself:

```text
.../apiops/artifacts/apis/catalog/policy.xml:9: error: 'SubscriptionInfo' does not contain a definition for 'Nope'
```

It's important to note that the gateway itself never deploys. `aspire publish` and `aspire deploy` both leave it out, since APIOps deploys API Management from the same artifacts the gateway ran. Aspire also still marks the pipeline API behind `aspire do` as experimental, so the package registers the step defensively: if a future Aspire release changes that API, you lose the step, not the gateway.

## TypeScript AppHosts

Not every team that uses Aspire writes its AppHost in C#, and with Aspire's support for TypeScript AppHosts, I wanted the gateway to be just as usable from that side. Every public method in the package carries `[AspireExport]`, which lets the Aspire CLI generate the same API for a TypeScript AppHost from the package's own metadata. Add the package to `aspire.config.json`, run `aspire restore`, and the gateway is available alongside everything else:

```typescript
const catalog = await builder.addDotnetProject('catalog', '../Catalog/Catalog.csproj');
const key = await builder.addParameter('apim-key', { secret: true });

const apim = await builder.addApimLocal('apim');
await apim.withArtifacts('../apiops/artifacts');
await apim.withBackend('catalog-backend', catalog);
await apim.withSubscription('local-dev', key, { scope: 'all' });

const storefront = await builder.addDotnetProject('storefront', '../Storefront/Storefront.csproj');
await storefront.withApimLocalReference(apim, 'local-dev');
```

TypeScript has no method overloads, so two methods get their own names there: `withApimLocalReference` stands in for the C# `WithReference(apim, subscription)`, and `withNamedValueParameter` sets a named value from a parameter. The repository's CI generates this API from a freshly built package, type-checks the TypeScript copy of the sample, runs it, and checks that the Storefront gets its items back through the gateway, so the TypeScript path gets the same scrutiny as the C# one.

## What's next

The Aspire work is split into four milestones, each shipped as its own release, and this post covers the first two. The [tracking issue](https://github.com/jgarverick/apim-local/issues/43) has the full plan, but two pieces are worth calling out:

- **Tooling for Aspire-run gateways.** The VS Code extension will find a gateway that Aspire started without any manual settings, and the policy debugger will attach to it, so a breakpoint in a policy expression works the same whether you started the gateway yourself or Aspire did. The dashboard also picks up a few more commands, such as minting a development token and showing a policy's effective, merged XML.
- **A bridge to Microsoft's integration.** For teams that already model API Management with Microsoft's Aspire integration, a `RunAsApimLocal()` method will run that model locally through apim-local, the way other Azure integrations run against an emulator. That one depends on how Microsoft's preview package settles, so it'll stay a preview until theirs does.

To try it today, add [`ApimLocal.Aspire.Hosting`](https://www.nuget.org/packages/ApimLocal.Aspire.Hosting) to your AppHost, or clone the repository and run the [sample](https://github.com/jgarverick/apim-local/tree/main/samples/aspire-apim-local), which runs without a container runtime if you set `ApimLocal:Mode` to `project`. The [Aspire guide](https://github.com/jgarverick/apim-local/blob/main/docs/aspire.md) covers every method, the dashboard features, and the TypeScript side in more detail.

As before, apim-local is a development aid, not a replacement for Azure API Management, and running it under Aspire doesn't change that: it emulates a subset of policies, and the [policy reference](https://github.com/jgarverick/apim-local/blob/main/docs/policies.md) lists what it supports. The management key the AppHost generates shows in the dashboard's view of the gateway's environment, so treat the dashboard, like the gateway, as something that stays on your development machine. If you try it out, I'd love to hear how it fits into your workflow, and the [issues](https://github.com/jgarverick/apim-local/issues) are open for anything that doesn't.
