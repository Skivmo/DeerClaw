# DeerClaw

A model-agnostic, markdown-driven behavioral harness for autonomous AI agents. DeerClaw gives any LLM-based agent a structured workspace: context engineering, role-based logic routing, persistent long-term memory, and an operative security policy. It is declarative: the files are the framework, and the host runtime enforces what markdown cannot (see `SECURITY.md` Section 0).

## Core Principles

1. **Context Engineering:** Proactively manage conversational and operational context to optimize token usage, ensure relevance, and maintain focus. See `CONTEXT_ENGINEERING.md`.
2. **Logic Routing:** Direct tasks to the most appropriate model role (orchestrator, cloud_fast, local_private, research) based on task type, sensitivity, and resource requirements. Roles map to real models in `config/model-map.yaml`; operative rules live in `memory/routing-rules.md`. See `LOGIC_ROUTING.md`.
3. **Long-Term Memory:** A persistent, curated memory system (`MEMORY.md` plus daily logs in `memory/`) stores accumulated knowledge, operator preferences, and significant insights across sessions.
4. **Security First:** An operative policy (`SECURITY.md`) with absolute prohibitions, gated actions, an append-only audit log, and prompt-injection detection. Secrets (override phrases, channel identities) live in the gitignored `SECURITY.local.md`.

## Quick Start

1. Clone this repo into your agent workspace.
2. Start a session with your agent and tell it to read `BOOTSTRAP.md`.
3. Bootstrap walks you through the install: naming the agent, defining the models, creating the operator profile, declaring channels, and setting the override phrase.
4. Bootstrap deletes itself when done. `AGENTS.md` is the daily operating manual from then on.

## Runtime Interface Requirements

The harness assumes the host runtime provides these primitives. Adopters on other runtimes must wire them up or stub them out:

- File read/write/edit inside a persistent workspace directory
- `memory_search` (semantic search over memory files) and `memory_get` (precise snippet retrieval)
- The daily memory convention `memory/YYYY-MM-DD.md`
- Heartbeat polling with a configurable prompt; the agent replies `HEARTBEAT_OK` when nothing needs attention
- Cron or scheduled tasks for precise timing
- Session/sub-agent spawning with isolated context
- A skill mechanism driven by `SKILL.md` files
- State tracking convention `memory/heartbeat-state.json`
- Optional: TTS, browser control, messaging channels

## Layout

| Path | Purpose |
|------|---------|
| `BOOTSTRAP.md` | First-run install wizard. Deleted after setup. |
| `AGENTS.md` | Workspace operating manual: memory, safety, heartbeats, group behavior. |
| `IDENTITY.md` | Agent name, vibe, emoji. Filled during bootstrap. |
| `SOUL.md` | Core truths, boundaries, continuity. |
| `USER.template.md` | Template for the private, gitignored `USER.md` operator profile. |
| `MEMORY.template.md` | Starter structure for `MEMORY.md`. |
| `HEARTBEAT.md` | Optional periodic checklist (memory maintenance, routing review). |
| `SECURITY.md` | Operative security policy. |
| `SECURITY.local.template.md` | Template for the gitignored `SECURITY.local.md` (override phrases, channel identities). |
| `CONTEXT_ENGINEERING.md` | Context management strategies. |
| `LOGIC_ROUTING.md` | Routing principles; points to operative rules. |
| `ARCHITECTURE.md` | Instance architecture overview. Filled during bootstrap. |
| `config/model-map.yaml` | Logical role to actual model mapping. |
| `config/providers.yaml` | Provider connection templates. Keys via env vars only. |
| `memory/routing-rules.md` | Operative role-based routing rules, feedback schema, history. |
| `TOOLS.template.md` | Template for local tool notes (copy to `TOOLS.md`, gitignored). |

## License

MIT, dual copyright (upstream + adopter). See `LICENSE`.
