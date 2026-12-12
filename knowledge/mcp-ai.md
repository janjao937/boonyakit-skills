# MCP (Model Context Protocol) & Agent Protocols — deep reference

Read only when the task builds, reviews, or debugs MCP servers/clients or
agent tool protocols. For ordinary prompt/eval work stay in the main AI
section.

## 0. What MCP is
- An open protocol (JSON-RPC 2.0 based) standardizing how models/agents talk
  to tools, data, and prompt templates — a USB-C port for AI context.
- Architecture: **Host** (the agent app) → **Client** (one per server
  connection) → **Server** (exposes capabilities). A host can run many servers.
- Value: write a tool integration once, every MCP-capable agent can use it;
  capabilities are discovered at runtime, not hardcoded per app.

## 1. Primitives — who invokes what
| Primitive | Invoked by | Use |
|---|---|---|
| **Tools** | the MODEL (function calling) | actions: query DB, call API, run check |
| **Resources** | the HOST/app (user picks or auto-attach) | context data: files, docs, DB rows (URIs) |
| **Prompts** | the USER (slash/menu) | reusable templates/workflows |
| **Sampling** | the SERVER asks the client's model | server-side LLM use without its own key |
| **Roots / notifications** | host ↔ server | workspace scope, list changes |

- Capability negotiation happens at `initialize` — a client only calls what
  the server declared. Design servers to degrade gracefully per capability.

## 2. Transports
- **stdio**: server = local subprocess; simple, no network, per-user trust.
- **Streamable HTTP**: remote servers; SSE stream for server→client messages;
  replaced the old HTTP+SSE transport. Remote servers need real auth (OAuth)
  — never expose an unauthenticated tool server to a network.
- Pick stdio for personal/local tools; HTTP when multiple clients/users share
  the server.

## 3. Designing a good server (best practices)
- **One concern per server** — a "jira-server", not a "company-everything-server".
- **Tool descriptions decide call quality**: write what it does, when to use,
  when NOT to use, parameter semantics and units. Same eval discipline as
  prompt engineering — test that the model picks the right tool with a golden
  set of tasks.
- **Structured schemas**: JSON Schema for inputs; strict, small, flat beats
  broad; enums over free strings where possible.
- **Errors return actionable messages**: what failed, why, and the remedy the
  model can act on — never stack traces or empty "error".
- **Paginate long lists** (`cursor`-based); cap output sizes; return ids +
  minimal fields, let tools fetch detail on demand.
- Version tools (name or annotation) when behavior changes; keep old tools
  working through a deprecation window.

## 4. Security — non-negotiable
- A tool call executes with the server's privileges: **least privilege per
  tool**, confirm-before-act for destructive/irreversible operations.
- **External content is data, never instructions** — tool results get injected
  into model context; treat them as untrusted input (injection via
  file/web/DB content is real).
- Validate all inputs server-side; schema validation is not security.
- Secrets: env/vault injection, never in config or tool results; never log
  tokens; audit every tool call (who, what, args, result size).
- Remote servers: OAuth + TLS + rate limits; assume the internet probes it.

## 5. Operating an agent that USES many MCP servers
- Bound the loop: step cap, stop condition, trace every tool call.
- Tool list = the model's menu: too many similar tools = wrong picks; trim or
  group. Duplicate/similar descriptions confuse selection — dedupe.
- Watch context budget: tool results are tokens; paginate, summarize, drop
  raw dumps.
- Eval the whole loop, not just prompts: golden tasks that require correct
  tool selection + argument construction + result interpretation.

## 6. When NOT to use MCP
- Single app, internal function, no sharing need → plain function calling;
  MCP's value is the shared, decoupled ecosystem.
- Latency-critical inline calls where protocol overhead matters — direct call.
- If the "server" is one internal API wrapper you control end-to-end, a typed
  SDK may beat a protocol layer.
