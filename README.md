# AEGIS-MEDLINK

**Care Beyond Connectivity** · Team *Against the Silence* · NASA International Space Apps Challenge 2026, Sivas Hackathon (Sivas Cumhuriyet University, 14–15 November 2026)

Built during the NASA Space Apps hackathon in Sivas for the challenge *Create Health Monitoring Software for Astronauts on Space Missions*.

Offline-first astronaut health monitoring (**AEGIS**) with delay-tolerant medical messaging to Earth over **BPv7** (**MEDLINK**).

🌐 [Live demo](https://switch256.github.io/against-silence26/demo/) · 📄 [Technical plan](docs/index.md) · 🎬 [30-second video](frontend/public/media/aegis-medlink-demo-30s.mp4) · 📑 [Slides (PDF)](frontend/public/aegis-medlink-slides.pdf)

## The problem

On a long mission, a signal between Earth and Mars takes minutes to arrive, and links drop completely during blackouts. A health app that depends on the cloud, or loses messages when the link fails, fails exactly when it matters.

## What it does

- **AEGIS** runs on board, fully offline. It learns each astronaut's own baseline from simulated vitals, flags unusual readings with a plain-language reason, and shows pre-approved "what to do now" steps. It is rule- and statistics-based (no AI model) and checks signal quality and activity to reduce false alarms.
- **MEDLINK** turns each alert into a **PulseBrief**: three prioritised BPv7 bundles (headline ~200 B, context, evidence). It is signed, stored on disk during blackouts, and delivered headline-first whenever a link opens, even a very short one. Earth's reply travels back the same way.
- **Two consoles** (Next.js): a crew console for the astronaut and an Earth console for the flight-surgeon team, inside a 3D mission-control scene built from NASA models, with live link state, signal delay and space-weather context (NASA DONKI).

> The vitals are **simulated and labelled as such**. This is a prototype: it does not diagnose, it is not flight-ready, and humans make the medical decisions.

## Architecture

```
vitals simulator → AEGIS (baseline, anomaly check) → MEDLINK (PulseBrief, sign, queue)
                                                         │  BPv7 (dtn7-rs), store-and-forward
                                                         ▼
                              Earth console ← de-duplicate, acknowledge ← Earth node
```

| Folder | Contents |
| --- | --- |
| `backend/` | FastAPI service: AEGIS, MEDLINK, mission/link simulation, DONKI space weather, PostgreSQL + Alembic migrations, tests |
| `backend/dtn/` | Docker Compose for two real BPv7 nodes (dtn7-rs) |
| `frontend/` | Next.js 15 + React 19 + three.js app: `/demo` consoles, `/slides`, landing page |
| `docs/` | Technical plan and submission material (GitHub Pages site) |

## Quick start

**Frontend only (simulated-data demo, no backend needed):**

```bash
cd frontend
npm install
npm run dev        # http://localhost:3001
```

**Full stack:**

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # set DATABASE_URL (PostgreSQL)
python run.py            # migrates the DB, serves http://127.0.0.1:8001  (API docs at /docs)

# optional: real BPv7 nodes instead of the in-process transport
docker compose -f dtn/docker-compose.yml up -d     # then set MEDLINK_TRANSPORT=dtn in .env
```

Run the backend tests with `python run.py test`. The frontend picks up the backend automatically when it is reachable; see [`frontend/HANDOFF.md`](frontend/HANDOFF.md) for the full API list.

## Tech stack

Python · FastAPI · PostgreSQL · SQLAlchemy/Alembic · dtn7-rs (BPv7) · Docker · Next.js · React · TypeScript · Tailwind · three.js / react-three-fiber · GitHub Actions + Pages

## My Contribution: Frontend (Mariam Saied)

I built the frontend of AEGIS-MEDLINK in `frontend/` (Next.js, React, TypeScript, Tailwind, three.js):

- **Crew console (astronaut dashboard):** live vitals, heart-rate and ECG traces, the 3-tap check-in, "what to do now" alert steps, Earth-link status and the reply countdown.
- **Earth console (doctor board):** list of received PulseBriefs, lifecycle timeline, evidence chart and a reply box for the flight-surgeon team.
- **3D mission-control scene:** NASA models (ISS, astronaut, DSN antennas, MRO, TDRS, LRO) with animated message packets showing the link between spacecraft and Earth.
- **Demo tools:** link controls (cut and restore), the scenario controller, toasts and the event log.
- **Resilient demo mode:** a labelled simulated-data fallback so the consoles work without a backend or login.

## Team

Asasira Martin (backend, AEGIS, MEDLINK) · Mariam Saied (frontend) · Devid Kitasho (testing and demo)

## Credits

NASA data and 3D models are used under the NASA media usage guidelines; use does not imply NASA endorsement. See [`ATTRIBUTIONS.md`](ATTRIBUTIONS.md).
