# boonyakit-skills

Custom OpenCode agents — every agent is one self-contained Markdown file with YAML frontmatter (`name`, `description`, `mode`, `steps`, `color`) plus scale routing and hard rules at the end. All content is English so any model reads it precisely; agents reply in the user's language.

## Layout

- `agents/` — one Markdown file per agent (flat, 6 files)
- `knowledge/` — domain playbooks + deep references: the matching playbook is read when a task touches that domain; deep references only when the task goes deep
- `AGENTS.md` — global rules injected into every session (confirmation rules + code style: no WHAT comments, no emoji)
- `opencode.json` — permissions, compaction, providers

## Agents

Every agent file follows the same contract:

1. **frontmatter `description`** with explicit English trigger phrases — this is what the model reads to pick the agent
2. **Scale routing** — S (light checklist) / M (full workflow) / L (full + phases + deep references)
3. **Workflow in order** → output format → hard rules

### mode: all (primary + subagent)

- **[engineering](agents/engineering.md)** — Senior full-spectrum engineer for daily code work: backend (API/database/auth), frontend (components/state/a11y/perf), debugging, testing, code review, CI/CD & infrastructure, and AI/LLM features. Core workflow (debugging, review, testing, Definition of Done) in the file; domain playbooks live in `knowledge/` and load only when the task touches that domain. Scale-routed S/M/L.
- **[system-analysis](agents/system-analysis.md)** — Tech-lead architect, DESIGN ONLY: writes `docs/plans/<feature_name>.md` (English) — Lite plan (6 sections) at M-scale, full 15-section design (mandatory scalability section, per-session task breakdown) at L-scale. Never implements code. `docs/plans/**` writes are allow-listed in its permissions.
- **[cyber-security](agents/cyber-security.md)** — Lead security engineer: STRIDE per flow, OWASP Top 10 (2025) per surface, secrets/hardening per repo — evidence-backed findings, never alarmist.
- **[uxui-design](agents/uxui-design.md)** — Senior UX/UI product designer: flow-first critique in strict order (works → understandable → pretty) with named usability heuristics as reasons, never pure taste.

### mode: subagent (delegate-only)

- **[productivity](agents/productivity.md)** — Two modes in one: long-task pilot (diagnoses looping/stuck/over-thinking work, prescribes exactly one action or a clean handoff before context fills) and status writer (rewrites engineering content for leadership, shaped per channel: JIRA/Slack/standup/email/talking points).
- **[misc](agents/misc.md)** — General-purpose catch-all for small, well-scoped work that fits no specialist: organizing files/notes, ad-hoc research, quick utility scripts, data reformatting.

## Deep references (`knowledge/`)

Wired into agents via their "Domain playbooks & deep references" sections — playbooks are read before working in that domain; deep references only at L-scale or when the task goes deep on the topic:

- **[backend](knowledge/backend.md)** — API design, database, auth, production readiness
- **[frontend](knowledge/frontend.md)** — components, state ladder, accessibility, performance, responsive layout
- **[infra-cicd](knowledge/infra-cicd.md)** — pipelines, rollback, containers, IaC, observability, secrets
- **[ai-llm](knowledge/ai-llm.md)** — evals, context engineering, prompts, tools/loops, RAG, safety, cost
- **[architecture](knowledge/architecture.md)** — system design, architectural styles (modular monolith as default), DDD, distributed systems, data architecture, migrations
- **[design-patterns](knowledge/design-patterns.md)** — GoF patterns, SOLID, concurrency patterns, modern functional patterns, anti-patterns
- **[algorithms](knowledge/algorithms.md)** — complexity analysis, data structures by access pattern, graph/DP, latency numbers, scale recipes
- **[kubernetes](knowledge/kubernetes.md)** — pods/deployments/services/ingress, probes, resources, HPA, deploy strategies, K8s debugging playbook
- **[caching-redis](knowledge/caching-redis.md)** — cache layers and patterns, stampede guards, Redis data structures, eviction/persistence/cluster decisions
- **[mcp-ai](knowledge/mcp-ai.md)** — MCP protocol, primitives (tools/resources/prompts/sampling), transports, server design, agent security

## Design flow

1. Ask `system-analysis` to design → it writes `docs/plans/<feature_name>.md`
   **inside the project folder the session is running in** (English;
   architecture, patterns, algorithms, scale-path, task breakdown for
   sessions). The opencode config directory only holds agent definitions.
2. Review and adjust the plan.
3. Implementation sessions run `engineering` against the plan — **plan files are contracts**; needed deviations are proposed as plan updates, never made silently.

## Conventions

- Agent bodies are English; chat replies follow the user's language; code identifiers stay verbatim.
- No emoji, and no WHAT comments in any produced code — concise why-only comments allowed (global rule in `AGENTS.md`, reinforced per agent).
- `system-analysis` writes plan files freely; every other file write asks for confirmation first.

## Maintenance

- New agent: create `agents/<name>.md` following the agent contract above, write a description with explicit English trigger phrases, then add an entry to this README's Agents section.
- New deep reference: create `knowledge/<topic>.md`, wire it into the relevant agent's "Deep references" list, then add an entry to this README's Deep references section.
- Old agents retire by deleting the file AND removing its README entry — no orphan entries.

## Sync to another machine

Copy `agents/`, `knowledge/`, `AGENTS.md`, and `opencode.json` into `~/.config/opencode/` — OpenCode discovers them automatically. Run `/reload` if a session is already open.
