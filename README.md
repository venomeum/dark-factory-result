# Venomeum Dark Factory — Stage 1 submission

Solo entry by **venomeum** to the Dark Factory Hackathon (Exposure track).

A three-seat agent factory — planner, builder, checker — worked in one BAND
room and produced the Stage 1 service in `stage-1/`. Stage 1 is complete;
Stages 2–4 were not completed (Stage 2 stalled on model-provider rate
limits, and no code was hand-built outside the room to fake it).

## How to read this repository

- `FACTORY.md` — factory design, seats, costs, failure handling, tools/models.
- `mandates/` — one generic mandate per seat (planner, builder, checker),
  each naming its harness and model.
- `room.json` — full BAND room session download, unchanged.
- `usage.json` — model usage summary (free tier, $0 spend).
- `stage-1/` — the complete Stage 1 service: `Dockerfile`, `RUN.md`, source.
  Build and run it by following `stage-1/RUN.md`; it serves offline from a
  clean container.

Room: https://app.band.ai/rooms/fd92b4f7-ce2e-4307-bcc6-49b08e6e50f4
Repository: https://github.com/venomeum/dark-factory-result

Credits: muse.ai (main builder), gemini.google.com (UI/UX),
grok.com (UI/UX input), claude.ai (auditor).
