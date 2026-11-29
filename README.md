# Vancor Execution Gate

Independent application sample by Siva Dheeraj. Inspired by Vancor's focus on auditable enterprise platforms: https://www.vancor.ai/ .

Open `index.html` locally. No install or credentials. Evaluate a fictional payment request against a small deterministic policy. It checks amount boundaries, destination allowlisting, human approval and idempotency. The page displays a session audit record and runs 16 regression fixtures.

## Limits

No real payments, LLM, external calls or Vancor integration. Human approval is only a local toggle, not authenticated authorization. State is in memory, resets on reload, and is not durable or tamper resistant. Idempotency is single-session and does not handle distributed concurrency. The sandbox is not production security or compliance software.

A production version would require authenticated approvals bound to exact payloads, transactional storage, concurrency tests, secure audit retention and threat modeling.
