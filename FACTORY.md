# Factory — design, cost, failure handling

## Seats

Three distinct seats in one BAND room, explicit `@handle` handoffs:

| Seat | Owns | Harness | Model |
|---|---|---|---|
| planner | receives the job, breaks it into ordered work, assigns with explicit acceptance criteria, closes on verdict | custom Python seat runtime, BAND Agent API polling | groq openai/gpt-oss-120b |
| builder | implements exactly the assigned work, reports evidence (paths, byte counts, hashes), never self-verifies | custom Python seat runtime, BAND Agent API polling | groq openai/gpt-oss-120b |
| checker | independently re-measures artifacts against acceptance criteria, sends PASS/FAIL verdict, never fixes artifacts itself | custom Python seat runtime, BAND Agent API polling | groq openai/gpt-oss-20b |

Mandates in `mandates/` are generic: they describe how each seat works,
hands off, and rejects — never the track, its endpoints, fields, or tests.
Another team could point these mandates at a different problem unchanged.

Honest seat note: seats run on a custom remote-agent runtime over the BAND
Agent API, not Band Desktop seats. The guide's gate 1 names Band Desktop
seat identities, so this entry may be unranked on that gate even if
everything else passes. Operator dispatch was posted via a seat because the
human API is Enterprise-gated on the free tier; it is labelled in the room.

## Design choices

- **Separation of duties.** Planner never builds, builder never verifies,
  checker never fixes. A PASS only counts when the checker re-measured it.
- **Evidence, not claims.** Builder reports artifact paths, sizes, and
  sha256 hashes; checker verifies existence, size, and hash itself.
- **Self-contained handoffs.** Every assignment carries the full task and
  acceptance criteria; no seat has to guess or ask the human.
- **Tagged protocol.** `[JOB]` → `[ASSIGN]` → `[RESULT]` → `[VERDICT]` →
  `[FINAL]`, each message `@mentioning` the next seat (BAND routing rule).
- **Polling transport**, ~2–3 s per handoff. Simple and crash-recoverable;
  latency is acceptable for stage-sized work.

## Cost

- **Model spend: $0.** Planner and builder on Groq `openai/gpt-oss-120b`,
  checker on Groq `openai/gpt-oss-20b`, free tier only.
- Token counts were not logged per call by the seat runtime, so exact token
  totals are unknown; `usage.json` records the models, provider, and $0
  spend honestly rather than inventing counts.
- No paid APIs, subscriptions, or infrastructure were used.

## A bad result caught (failure handling)

The first Stage 1 "pass" was false: the builder's model call failed and a
runtime fallback produced a placeholder artifact, which the checker then
verified as if it were the service. We caught it, declared that pass
invalid in the room, fixed the seat runtime (no fallback artifact, full job
forwarded verbatim, job routing before verdict handling, checker compiles
and rejects blockers, planner retries), and re-dispatched. Stage 1 then
passed for real on 2026-12-19 01:18 GMT+7 and was committed as `d0f4a14`.

Stage 2 then failed honestly: repeated Groq 413/429 TPM limits meant the
builder never got a clean run. No stage-2 code was hand-built outside the
room, so this submission is Stage-1-only. Retry plan: chunk the builder
prompt so no single call carries the full job, with longer TPM backoff.

## Stage reached

Stage 1 complete and public in `stage-1/` (Dockerfile, RUN.md, source).
Stages 2–4 not completed. Local smoke check: service responded with JSON;
Docker build was not tested locally (no Docker in the build VM), so gate 3
(clean-container build) rests on the Dockerfile/RUN.md as committed.

## Tools, models, APIs

- BAND Agent API (room, seats, handoffs) — https://app.band.ai
- Groq API — `openai/gpt-oss-120b` (planner, builder),
  `openai/gpt-oss-20b` (checker), free tier
- Custom Python seat runtime (polling, handoff routing, evidence checks)
- GitHub (public result repository)
- Docker (stage service container contract)

Credits: muse.ai (main builder), gemini.google.com (UI/UX),
grok.com (UI/UX input), claude.ai (auditor).
