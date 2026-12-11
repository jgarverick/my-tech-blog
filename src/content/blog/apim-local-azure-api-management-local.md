---
title: "Run APIM Policies Locally (and Offline) with apim-local"
description: "A local .NET gateway for exercising supported Azure API Management policies against APIOps artifacts, without an Azure connection or cloud round trip."
pubDate: "2026-12-10"
updatedDate: "2026-12-10"
tags: ["Azure API Management", "APIOps", ".NET", "YARP"]
draft: false
---
Testing an API Management policy change against a deployed gateway adds a cloud round trip to every edit. I built [apim-local](https://github.com/jgarverick/apim-local) so its supported policy subset can run on a developer machine against the artifacts produced by [APIOps](https://github.com/Azure/apiops). With local settings and a local backend, you can exercise request behavior without connecting to Azure or deploying an APIM instance.

![Illustrative diagram of APIOps artifacts and local settings flowing through the apim-local policy pipeline to a backend, with traces surfaced in its local control panel](/images/blog/apim-local-azure-api-management-local/architecture.svg)

_Figure 1 – An illustrative view of the documented request flow._

The gateway reads global, product, API, and operation policies, then resolves `<base />`, policy fragments, and named values. APIM-style `@(...)` and `@{...}` expressions are compiled with Roslyn as part of configuration loading, so errors can be traced to their policy source.

> **APIOps: API configuration as code.** The APIOps toolchain extracts APIM service configuration into files that can be reviewed and promoted through source control and CI/CD. `apim-local` reads those artifacts to exercise supported policies locally. The original [Azure/apiops](https://github.com/Azure/apiops) repository is archived; its notice points to Microsoft's [apiops-cli](https://github.com/Azure/apiops-cli).

YARP then handles the network hop through the local gateway:

> **YARP: the forwarding layer.** [YARP](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/direct-forwarding?view=aspnetcore-10.0) is a .NET reverse-proxy toolkit; its `IHttpForwarder` handles the HTTP hop to a backend. `apim-local` adds the APIM-specific routing and policy pipeline around it, so local policy behavior can be exercised against a backend without an APIM instance.

The project is available through all three paths:

> **Released in v1.0.1.** Install the [apim-local .NET tool](https://www.nuget.org/packages/apim-local) with `dotnet tool install --global apim-local`, run the [Docker image](https://github.com/jgarverick/apim-local/pkgs/container/apim-local) from `ghcr.io/jgarverick/apim-local`, or add the [APIM Local extension for VS Code](https://marketplace.visualstudio.com/items?itemName=jgarverick.apim-local) to manage, send, trace, and debug against the gateway from your editor.

A few details shape how it works:

- **Local artifacts and settings stay separate.** APIOps artifacts describe APIs, policies, products, subscriptions, and backends. The local settings file supplies values that should not come from an extract, including subscription keys, secret named values, and local backend URLs. Publisher overrides can sit between those two sources.
- **The request path follows APIM policy scopes.** The gateway applies global, product, API, and operation policies around request forwarding. The forwarder uses [YARP](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/direct-forwarding?view=aspnetcore-10.0), and hot reload recompiles changed configuration while keeping the previous version active if the new one has errors.
- **Policy expressions can be debugged as generated C#.** The gateway writes source files and symbols under `.apim-local/generated`, with each method tied back to its policy file and line. The repository includes VS Code launch and attach configurations, plus a script that exercises breakpoints across a policy hot reload. See the [debugging guide](https://github.com/jgarverick/apim-local#debug-policy-expressions).

![Official APIM Local demonstration of setting a breakpoint in a policy and stopping in the policy expression](/images/blog/apim-local-azure-api-management-local/vscode-demo-debugging.gif)

_Figure 2 – The released VS Code extension stops on the policy expression with `context` and locals available._

- **Identity and OAuth scenarios can be exercised locally.** Configured user and group mappings, including subscription owners, populate `context.User`. An opt-in OAuth emulator supports client-credentials requests and local JWT token exchange using [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693). The sample also covers `send-request` and the process-local value-cache policies.
- **The control surface makes policy behavior inspectable.** It shows request traces with policy source locations and timings, plus snapshots of the client request, forwarded backend request, backend response, and final response. A built-in console can send requests through the same pipeline; the control surface has no external dependencies and works offline.

![Official APIM Local demonstration of sending a request and opening its policy trace](/images/blog/apim-local-azure-api-management-local/vscode-demo-send-request.gif)

_Figure 3 – The VS Code extension sends an operation request and opens the resulting policy trace and request stages._

**How it differs from Microsoft's VS Code extension.** The [Azure API Management extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-apimanagement) is a broader management surface: it can create APIM instances, import and edit APIs, edit policies, test operations, and debug policies. Microsoft's [tutorial](https://learn.microsoft.com/en-us/azure/api-management/visual-studio-code-tutorial) uses an APIM instance and subscription key, and uploads policy edits to the service. `apim-local` takes a narrower route: it loads APIOps artifacts into a local runtime and exercises its supported policy subset against local settings and backends, without connecting to an APIM instance. The published [APIM Local extension](https://marketplace.visualstudio.com/items?itemName=jgarverick.apim-local) brings that local runtime into VS Code for starting or attaching to a gateway, inspecting traces, sending requests, editing and viewing policies, and debugging policy expressions. The tools complement each other: use Microsoft's extension to manage and test the service in Azure; use APIM Local for the offline development loop.

This remains a development aid, not a replacement for Azure API Management: it does not emulate the management plane or developer portal, and some policies are unsupported or skipped with a warning. User and group mappings are descriptive metadata, not caller authentication or access control. The OAuth emulator is not an authorization server for real users or production, and its client scope allowlist does not establish a subject's authorization. Value-cache entries are in-memory, per-process, and aren't automatically bounded by token expiry. The local control surface and API can expose keys, tokens, user details, and named values, so keep the gateway private to the development machine. The [README](https://github.com/jgarverick/apim-local) documents current supported policies and differences; compare those with Microsoft's [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) before relying on a local run as proof of production behavior.
