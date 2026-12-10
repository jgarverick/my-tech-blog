---
title: "Run APIM Policies Locally (and Offline) with apim-local"
description: "A local .NET gateway for exercising supported Azure API Management policies against APIOps artifacts, without an Azure connection or cloud round trip."
pubDate: "2026-12-11"
tags: ["Azure API Management", "APIOps", ".NET", "YARP"]
draft: true
---
Testing an API Management policy change against a deployed gateway adds a cloud round trip to every edit. I built [apim-local](https://github.com/jgarverick/apim-local) so its supported policy subset can run on a developer machine against the artifacts produced by [APIOps](https://github.com/Azure/apiops). With local settings and a local backend, you can exercise request behavior without connecting to Azure or deploying an APIM instance.

![Illustrative diagram of APIOps artifacts and local settings flowing through the apim-local policy pipeline to a backend, with traces surfaced in its local control panel](/images/blog/apim-local-azure-api-management-local/architecture.svg)

_Figure 1 – An illustrative view of the documented request flow, not a product screenshot._

The gateway reads global, product, API, and operation policies, then resolves `<base />`, policy fragments, and named values. APIM-style `@(...)` and `@{...}` expressions are compiled with Roslyn as part of configuration loading, so errors can be traced to their policy source.

<aside class="callout">
<p><strong>APIOps: API configuration as code.</strong> The APIOps toolchain extracts APIM service configuration into files that can be reviewed and promoted through source control and CI/CD. <code>apim-local</code> reads those artifacts to exercise supported policies locally. The original <a href="https://github.com/Azure/apiops">Azure/apiops</a> repository is archived; its notice points to Microsoft's <a href="https://github.com/Azure/apiops-cli">apiops-cli</a>.</p>
</aside>

<aside class="callout">
<p><strong>YARP: the forwarding layer.</strong> <a href="https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/direct-forwarding?view=aspnetcore-10.0">YARP</a> is a .NET reverse-proxy toolkit; its <code>IHttpForwarder</code> handles the HTTP hop to a backend. <code>apim-local</code> adds the APIM-specific routing and policy pipeline around it, so local policy behavior can be exercised against a backend without an APIM instance.</p>
</aside>

A few details shape how it works:

- **Local artifacts and settings stay separate.** APIOps artifacts describe APIs, policies, products, subscriptions, and backends. The local settings file supplies values that should not come from an extract, including subscription keys, secret named values, and local backend URLs. Publisher overrides can sit between those two sources.
- **The request path follows APIM policy scopes.** The gateway applies global, product, API, and operation policies around request forwarding. The forwarder uses [YARP](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/direct-forwarding?view=aspnetcore-10.0), and hot reload recompiles changed configuration while keeping the previous version active if the new one has errors.
- **Policy expressions can be debugged as generated C#.** The gateway writes source files and symbols under `.apim-local/generated`, with each method tied back to its policy file and line. The repository includes VS Code launch and attach configurations, plus a script that exercises breakpoints across a policy hot reload. See the [debugging guide](https://github.com/jgarverick/apim-local#debug-policy-expressions).
- **Identity and OAuth scenarios can be exercised locally.** Configured user and group mappings, including subscription owners, populate `context.User`. An opt-in OAuth emulator supports client-credentials requests and local JWT token exchange using [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693). The sample also covers `send-request` and the process-local value-cache policies.
- **The control surface makes policy behavior inspectable.** It shows request traces with policy source locations and timings, plus snapshots of the client request, forwarded backend request, backend response, and final response. A built-in console can send requests through the same pipeline; the control surface has no external dependencies and works offline.

**How it differs from Microsoft's VS Code extension.** The [Azure API Management extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-apimanagement) is a broader management surface: it can create APIM instances, import and edit APIs, edit policies, test operations, and debug policies. Microsoft's [tutorial](https://learn.microsoft.com/en-us/azure/api-management/visual-studio-code-tutorial) uses an APIM instance and subscription key, and uploads policy edits to the service. `apim-local` takes a narrower route: it loads APIOps artifacts into a local runtime and exercises its supported policy subset against local settings and backends, without connecting to an APIM instance. The tools complement each other: use the extension to manage and test the service in Azure; use `apim-local` for the offline development loop.

This remains a development aid, not a replacement for Azure API Management: it does not emulate the management plane or developer portal, and some policies are unsupported or skipped with a warning. User and group mappings are descriptive metadata, not caller authentication or access control. The OAuth emulator is not an authorization server for real users or production, and its client scope allowlist does not establish a subject's authorization. Value-cache entries are in-memory, per-process, and aren't automatically bounded by token expiry. The local control surface and API can expose keys, tokens, user details, and named values, so keep the gateway private to the development machine. The [README](https://github.com/jgarverick/apim-local) documents current supported policies and differences; compare those with Microsoft's [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) before relying on a local run as proof of production behavior.