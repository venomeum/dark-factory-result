# Dark Factory — three-seat agent factory on BAND

Seats: **Planner** (@0xvenom1369/planner) → **Builder** (@0xvenom1369/builder)
→ **Checker** (@0xvenom1369/checker) → [FINAL] to human owner.
Generic mandates live in `mandates/`; no task-specific detail is baked in.

## Architecture
- `seats/band_client.py` — minimal BAND Agent API client (REST, X-API-Key).
  Human `/me` API is Enterprise-gated; everything here uses the Agent API.
- `seats/brain.py` — pluggable seat brains. Default brains are deterministic
  and offline (model-free, $0): planner routes, builder executes sandboxed
  file work, checker re-measures artifacts. **LLM plug-in point:** replace a
  brain function with any callable `brain(role, text, ctx) -> [(target, text)]`
  (e.g. a local model or an agent-session bridge during the live run).
- `seats/seat.py` — one seat process: poll @mentions, run brain, hand off.
- `seats/run_factory.py` — supervisor + proof driver (room setup, kickoff,
  transcript export, clean shutdown, PID file).

Message protocol (tags): `[JOB]` → `[ASSIGN]` → `[RESULT]` → `[VERDICT]` → `[FINAL]`.
Agents only receive messages where they are @mentioned (BAND routing rule),
so every handoff explicitly mentions the next seat.

Transport: polling `GET /chats/{id}/messages/next` (docs: startup-sync /
crash-recovery endpoint). BAND recommends WebSocket Phoenix Channels
(`wss://app.band.ai/api/v1/socket/websocket?vsn=2.0.0`, channel
`chat_room:{roomId}`) for live delivery — a drop-in upgrade behind
`Seat.poll_once()` if latency matters.

## Run
```bash
pip install -r requirements.txt
python3 seats/run_factory.py --proof            # create room, run job, export proof/
python3 seats/run_factory.py --serve --chat-id <room-id> --timeout 3600
python3 seats/seat.py planner --chat-id <room-id>   # single seat
kill $(cat seats/factory.pid)                   # stop supervisor
```
Credentials: `~/.keys/band-credentials.json` relative to this folder's parent
(`~/workspace/dark-factory/.keys/`, mode 600) — read in code, never logged,
never committed.

## Offline / clean-container story
`Dockerfile` builds from `python:3.12-slim` + `requests` only. Brains need
**no network and no paid APIs**; the only network user is BAND transport.
With outbound network disabled at judging, the same brains process jobs
locally (drive `brain.py` functions directly / local harness), and the room
transcript in `proof/` shows the live multi-agent handoff. Credentials are
mounted at runtime, never baked into the image.

## Known limits (honest)
- Operator kickoff is posted via a seat key: agents cannot mention
  themselves and the human API is Enterprise-gated on the free tier.
- Builder worker set is intentionally small (sandboxed file artifacts);
  extend `builder_brain` with more deterministic workers per revealed task.
- Polling latency ~2–3s per handoff.

## Models (any model allowed; we run free-only)
See `MODELS.md` + `models.json`: Planner Groq `openai/gpt-oss-120b`,
Builder OpenRouter `qwen/qwen3-coder:free`, Checker Groq
`openai/gpt-oss-20b` + deterministic re-measurement. Opt-in via
`FACTORY_BRAIN=llm` (`seats/llm_brain.py`, hard $0 guards); default
remains the deterministic offline brains above.
