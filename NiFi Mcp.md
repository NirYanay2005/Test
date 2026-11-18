# NiFi MCP

## **What is the problem?**

People don't know what runs in their clusters or what a given flow, process group or processor does. Most legacy flows are undocumented, so understanding one means hours of clicking through the UI. They want something that explains a flow and tells them how it could be better.&#32;

In addition, people want something to help them debug when something goes wrong.

## **What are we trying to achieve? Can we measure success?**

Goal:&#32;

- Understand flows
- Improve flows
- Understand Legacy flows - and annotate them

. Measures:

1. Time-to-diagnose on a fixed a broken flow.&#32;
2. OPTIONAL - Weekly active users, counted from a `User-Agent: nifi-mcp/<version>` header in `nifi-request.log`.
3. A short survey after four weeks, as a secondary signal.

## **Who are the clients?**

All NiFi users, starting with those who own legacy flows. Three groups need different things:

- **Flow developers:** explain flows and suggest improvements.
- **On-call / ops:** find the root cause of a failure fast.
- **Newcomers inheriting legacy flows:** understand what a flow does and whether it's ready for NiFi 2.x.

## **Scope of the project:**

Phase 1: read-only explanation and diagnosis of flows. Phase 2: writes (start/stop, property changes), designed below but shipped only once phase 1 is in use. Testing the flows with testing framework is currently out-of-scope. The solution talks only to NiFi's REST API, never to the hosts NiFi runs on, so nifi-app.log stack traces are out of reach: diagnosis relies on bulletins, status history and flow configuration history.

Prometheus/Grafana metrics are out of scope. Short-term history comes from NiFi itself: status history (about the last 24h).

## Assumptions + Risks

| Assumption | Can break | Can be fixed by |
| --- | --- | --- |
| MCP wont be used | The project | Go to clients and tell them how they can use it. |
| Keycloak Works | JWT&#32; | Needs to be checked |
| AI will not use the MCP and  try to overlap it | Some usecases | Hope |
| NiFi 1.x and 2.x both accept X-ProxiedEntitiesChain from the server's certificate | Every tool on every cluster | A spike on one 1.x and one 2.x cluster before building tools; header format handled in each adapter |
| Bulletins, status history and config history are enough to diagnose without nifi-app.log | Diagnosis quality | Test the diagnose tools on real past incidents |
| Large flows fit in the model's context | Explaining big PGs and legacy flows | Summaries and paging in the tools, pre-computed evidence, the programmatic tool |
| Tool calls add no noticeable load to NiFi | Prod clusters | Rate limits in the gateway, short per-user caching, no recursive whole-flow pulls |
| The AI's explanations of legacy flows are correct | Trust, and the annotations saved on flows | Answers cite component ids as evidence; a person reviews annotations before they are saved |
| Test and prod clusters can be told apart by URL | Writes reaching a prod cluster | Allowlist the test URL pattern; TLS hostname verification; NiFi's own user policies still apply |

## Design

One remote MCP server serves every user, behind an MCP gateway (agentgateway) that validates every token. Users log in through our identity provider, and the server calls NiFi as that user with its own client certificate. No password or NiFi token reaches the agent, and the server stores neither.

&#91;embedded content: System architecture · client, identity provider, gateway, MCP server, NiFi clusters\]

The gateway is the only way into the MCP server, and the MCP server is the only thing that reaches NiFi.

1. The user adds the server URL to their MCP client (Claude Code, Codex). The first call gets `401`, pointing at the identity provider.
2. The client opens the browser login (OAuth 2.1 with PKCE). The identity provider checks the password against LDAP and issues an MCP token. The client holds it; the model never sees it.
3. Every tool call goes to the gateway and carries that token and the cluster's URL (the clusterUrl argument).
4. The gateway validates the token (signature against the identity provider's keys, issuer, audience, expiry), checks the clusterUrl argument (every tool: a NiFi host; write tools: a test-cluster URL only) and forwards the call. The MCP server accepts traffic only from the gateway and takes the username from the token's claims, never from a tool argument.
5. It asks that cluster for its NiFi version once (cached with a TTL) to pick the adapter and certificate, then calls it over mutual TLS and sends `X-ProxiedEntitiesChain: <user>`.
6. NiFi checks that the certificate may proxy, then applies the user's own policies and audit.

## Components

| Component | Role | Build or reuse |
| --- | --- | --- |
| MCP client (Claude Code, Codex) | Runs the login, holds the MCP token | Reuse |
| Identity provider (e.g. Keycloak federating LDAP) | Login page, issues MCP tokens | Reuse |
| MCP gateway (agentgateway, on OpenShift) | Validates every MCP token (signature, issuer, audience, expiry), serves the OAuth discovery metadata, checks the clusterUrl argument (NiFi hosts only, writes only on test clusters), audit log, rate limits; the only route to the MCP server | Reuse |
| NiFi MCP server (TypeScript, Streamable HTTP, stateless, on OpenShift) | Reads the user from the validated token, exposes the tools, asks each cluster its NiFi version, calls NiFi; one adapter per NiFi major version | Build |
| Certificates and trust | One client certificate per NiFi major version and one CA bundle for every cluster; no per-cluster registry | Config |
| NiFi clusters | Authorize every request as the real user | One-time setup |

## MCP server code

&#91;embedded content: MCP server code · ports and adapters: Index wires, the core holds the logic, adapters do the I/O\]

There is no cluster registry: the gateway decides from the cluster URL whether a call may run, and each cluster reports its own NiFi version, which picks the operator and the certificate. The tool list is the same for every cluster, because tools/list carries no cluster.

## NiFi setup, per cluster

- Add the server's certificate identity as a NiFi user that holds only the *proxy user requests* policy. It is a dedicated identity, not an admin: a request that loses the header gets 403, not admin rights.
- Put the certificate's CA in NiFi's truststore.
- The header value must match the NiFi user identity exactly (case-sensitive, after NiFi's identity mapping), so the identity provider's username claim is mapped to the form NiFi uses.
- NiFi honours the header only on certificate-authenticated requests. A username/password token plus the header acts as the token's owner.

## Why this design

Proxied identity needs no login page of our own, no password handling and no token store, and NiFi keeps enforcing per-user policies. Its cost is one powerful secret: the server's certificate can act as any user.

| Rejected alternative | Why not |
| --- | --- |
| Remote server with a per-user NiFi token vault | Needs our own auth service that sees users' passwords, an encrypted token store, and a re-login per cluster whenever a token expires |
| Local stdio server per user | The user's NiFi password sits in a config file the agent can read, and the guards live on the user's machine |
| Existing open-source NiFi MCP servers | Built around a static username and password or Knox; Python, while we work in TypeScript |

## Safety

- **Certificate:** one per NiFi major version, kept in the platform's secret store; a NetworkPolicy lets only the server reach NiFi; security sign-off before go-live.
- **Identity:** the username comes only from the token the gateway validated; a NetworkPolicy lets only the gateway reach the MCP server; every cache of NiFi data is keyed by user (the version cache is keyed by cluster URL).
- **Cluster URL:** the gateway forwards a call only when its `clusterUrl` matches the NiFi host pattern, and the server checks the same pattern before it connects. TLS hostname verification stays on, so an IP or alias missing from the cluster's certificate fails.
- **Writes:** read-only by default. The gateway allows a write tool only when its `clusterUrl` matches the test-cluster pattern (an allowlist of test URLs, not a denylist of prod), and a write needs explicit user approval through MCP elicitation.
- **Audit:** one log line per tool call (user, cluster URL, tool, target, outcome). Tokens and certificates are never logged.

## To verify

- How NiFi 1.x and 2.x each parse the header (newer builds require the outer `< >`).
- OAuth login against our identity provider from both Claude Code and Codex.
- Audience binding on the identity provider (Keycloak 26.7 lacks RFC 8707 resource indicators and needs an audience mapper).
- agentgateway: JWT validation must be configured explicitly (one published test found it serving every tool to anyone by default), and whether it serves the OAuth protected-resource metadata or the MCP server has to.
- agentgateway: the clusterUrl check needs a route-level `authorization` rule, because `mcpAuthorization` rules cannot read tool arguments. Try it on tools/call in the gateway PoC.
- The version probe: whether the proxied user can read `GET /nifi-api/flow/about` on 1.x and 2.x, and what a wrong-version certificate returns (handshake failure or 401), so the probe can tell them apart.

## Special Tools

- Diagnose Connection by ID - get status and configuration summary of a connection. Get the rates of the processors before and after the connection.
- Diagnose Processor by ID - get status and configuration of a processor. Get the state of the connections before and after the processors.&#32;
- Diagnose a PG - \*\*\*
- Programmatic tool - Lets the AI use multiple tools in a single tool cool to save on context.
- Get Skills Tool - in a git repo, we will have all of our skills in different pages. This tool will specify which are available (explained  in a short sentence) and where they are inside the repo.&#32;

## Missions

| Mission Name | Description | Estimation | SUM |
| --- | --- | --- | --- |
| PoC: proxied identity | Server certificate as a proxy user on one 1.x and one 2.x test cluster: header format, identity mapping, 403 when the header is missing | 1 days | 1 |
| PoC: login through the gateway | Keycloak → agentgateway → a stub MCP server, logging in from Claude Code and Codex (OAuth 2.1 + PKCE, audience mapper) | 3 days | 4 |
| agentgateway setup | On OpenShift: explicit JWT validation, a route-level authorization rule on the clusterUrl argument, OAuth metadata, rate limits, audit log | 4 days | 8 |
| Keycloak configuration | MCP client, username claim mapped to NiFi's identity form, audience mapper | 2 days | 10 |
| NiFi setup per cluster | Need to write a script and update services | 3 day&#32; | 13 |
| MCP server deployment | Image, ArgoCD app, NetworkPolicies (only the gateway reaches the server, only the server reaches NiFi), secret mounts | 3 days | 16 |
| CI pipeline | Build, lint, tests, image pushed to Artifactory, pinned Node, SDK and generated types | 2 days | 18 |
| Server skeleton | index.ts composition root, SDK v1 Server, stateless Streamable HTTP, extra.authInfo plumbing, logging | 2 days | 20 |
| Cluster lookup | NiFi model, INiFiFinder + ProbeNiFiFinder (version read from the cluster), nifis cache with TTL, NiFiGC | 2 days | 22 |
| Tool listing | StaticNiFiMCPToolLister: one tool list for every cluster | 1.5 days | 23.5 |
| Tool calling | SafeMCPToolAdapter (version check, findOperator), ToolOperatorMap, errors mapped to CallToolResult | 1.5 days | 25 |
| NiFi communication | BaseNiFiCommunicator (axios, mutual TLS, X-ProxiedEntitiesChain), V1/V2 communicators with their certificates | 3 days | 28 |
| Operators | BaseToolOperator, V1/V2ToolOperator, NiFi API types generated per version | 2 days | 30 |
| Read tools | Flow, process group, processor, connection, bulletins, status history, configuration history | 4 days | 34 |
| Diagnose tools | Diagnose connection, processor and process group (composite tools) | 4 days | 38 |
| Write tools | Start/stop and property changes with elicitation approval, on test clusters only | 4 days | 42 |
| Programmatic tool | Runs several tools in one call to save context | 2 days | 44 |
| Get Skills tool | Lists the skills in the git repo with a one-line description and their location | 1 days | 45 |
| Audit log | One line per tool call: user, cluster, tool, target, outcome; no tokens or certificates | 0.5 day | 45.5 |
| Unit tests | Filters, adapter, operators against recorded NiFi responses | 3 days | 48.5 |
| Contract tests | Every tool against NiFi 1.x and 2.x containers | 1.5 days | 50 |
| End-to-end and load test | Through the gateway from Claude Code and Codex; load check on a prod-like cluster | 1.5 days | 51.5 |
| Guides and onboarding | Confluence pointer skill, user docs, an onboarding session | 2 days | 53 |
| Pilot and success measurement | A few users for four weeks; time-to-diagnose, usage from the User-Agent header, short survey | 1 day + 4 weeks running | 54 |
