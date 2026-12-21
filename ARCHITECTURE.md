# Architecture Overview

_Filled in during bootstrap and kept updated as the instance evolves. Model identifiers live in `config/model-map.yaml`; this file describes the shape of the install, not every detail._

- **Core AI Models:** role-to-model mapping in `config/model-map.yaml`. Roles: orchestrator (required), cloud_fast, local_private, research, embeddings (optional). Fill in per-role provider/model there, not here.
- **Operational Framework (ReAct-like):** iterative cycle of internal reasoning (Thought), external action (Tool Call), and processing observations to systematically solve problems and self-correct.
- **Runtime Interface:** the host runtime must provide the primitives listed in README.md "Runtime Interface Requirements" (memory_search, memory_get, heartbeats, cron, sub-agent sessions, skills).
- **Tooling Layer:** provided by the runtime. Typical categories:
  - **File System:** read, write, edit files
  - **Shell Execution:** run commands
  - **Web Interaction:** search, fetch, browser control
  - **Messaging:** send messages, react, manage chats
  - **Memory:** semantic search and retrieval of daily and long-term context
  - **Sessions:** spawn sub-agents, list, and message other sessions
  - **Cron:** schedule tasks and reminders
  - **Image/PDF Analysis:** analyze visual documents
  - **TTS:** convert text to speech
- **Memory System:**
  - **Daily Notes:** `memory/YYYY-MM-DD.md` for raw, recent context
  - **Long-Term Memory:** `MEMORY.md` for curated, distilled learnings and significant events
- **Workspace:** <path> serves as the persistent working directory for all file operations.
- **Communication & Interaction:**
  - **Channels:** <list channels; operator identities recorded in SECURITY.local.md Section 6.1>
  - **Persona:** defined in `IDENTITY.md` and `SOUL.md`
  - **Reactions:** enabled/disabled per channel
  - **Voice (TTS):** enabled/disabled per channel
