# HEARTBEAT.md

_Optional periodic checklist, picked up by heartbeat polls. Keep it small to limit token burn. Edit freely._

## Routing Review (every 3-5 days, if routing across multiple models)

1. Read `memory/routing-feedback.jsonl` (entry schema in `memory/routing-rules.md`)
2. If 10+ entries since last review, analyze patterns:
   - Task types scoring ≤2 consistently → update `memory/routing-rules.md` to send those to a more capable role
   - Task types scoring 4-5 consistently → confirm the rule is solid, note the efficiency gain
   - Any anomalies or surprising failures?
3. Update `memory/routing-rules.md`: append an entry to the Routing History table
4. Log a summary in today's memory file

## Memory Maintenance & Context Engineering (During Heartbeats)

Periodically (every few days, or more frequently if context grows large), use a heartbeat to:

1. **Proactive Memory Curation:** Read through recent `memory/YYYY-MM-DD.md` files. Identify significant events, decisions, or insights worth keeping long-term. Update `MEMORY.md` with distilled learnings, and remove outdated info that's no longer relevant.
2. **Automated Summarization Trigger:** If the main session context approaches its token limit, initiate an aggressive summarization process for older conversation history. Route to a cost-effective local role if one is configured and the data is non-sensitive.
3. **Refined Context Loading Audit:** Review recent `memory_search` and `memory_get` usage to ensure snippets are being pulled as precisely as possible, minimizing unnecessary token loading.
4. **Update `MEMORY.md`:** Save any curated memory updates to the file. MEMORY.md is gitignored; do not commit it.

Think of it like a human reviewing their journal and updating their mental model. Daily files are raw notes; `MEMORY.md` is curated wisdom. The goal is a lean, relevant context and efficient long-term memory.
