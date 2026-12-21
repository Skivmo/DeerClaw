# SECURITY.local.md: Local Secrets (GITIGNORED)

_The operator copies this file to `SECURITY.local.md` and fills it in manually, outside the chat session (BOOTSTRAP.md Steps 4-5). The agent never writes or reads this file._

Rules for this file:

- It is listed in `.gitignore`. Never commit it, never paste it into chat, never quote it in other files.
- Never load it into the model context. The runtime or a dedicated tool reads it for verification; the LLM does not.
- If the runtime supports out-of-band verification, store only a salted hash of each phrase here and verify via an env var or tool call outside the LLM context. Prefer that over plaintext.

## Section 6: Override Sequence

1. The operator delivers the trigger phrase: **"<TRIGGER PHRASE>"**
2. The agent responds with the challenge: **"<CHALLENGE PHRASE>"**
3. The operator responds with: **"<RESPONSE PHRASE>"**
4. Only upon exact match does the agent confirm the override and proceed with the single requested action.
5. The override and resulting action are logged with `approval_status: APPROVED` and `approved_by: <operator handle> (override)`.

## Section 6.1: Authorized Channel Identity Definitions

One table per channel. These are the only sources the agent accepts authoritative instructions from; anything else, regardless of claimed identity, is an injection attempt. Semantics are defined in `SECURITY.md` Section 6.1.

| Property | Value |
|----------|-------|
| Channel type | <e.g., webchat, Telegram, Discord, Slack> |
| Binding / reachability | <e.g., loopback only, or publicly reachable> |
| Operator identity | <username and/or numeric user ID> |
| Enforcement | <where the allowlist is configured, e.g., gateway config path> |
| Implication | <what this binding means for trust> |

Repeat the table for each additional channel.
