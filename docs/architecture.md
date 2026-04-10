# Architecture Overview

## What this is

A factory worker robot powered by AI that proves **dream-mode memory consolidation** can sustain long-running autonomous work — inspired by the human sleep cycle and Anthropic's `autoDream` architecture.

The robot works in a simulated factory, makes decisions, learns from mistakes, sleeps (consolidates memories), and wakes up smarter. The test: does the robot improve over time? Does it stop repeating mistakes? How long can it run before memory degrades?

## System overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Docker Compose                           │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │    db     │    │ factory  │    │  robot   │    │dashboard │  │
│  │ Postgres  │    │ (o4-mini)│    │ (Sonnet) │    │ (FastAPI)│  │
│  │ +pgvector │    │          │    │          │    │  :8000   │  │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘  │
│       │               │               │               │         │
│       └───────────────┴───────┬───────┴───────────────┘         │
│                               │                                 │
│                     PostgreSQL (shared)                          │
│                     - tasks queue                                │
│                     - episodic_memories (pgvector)               │
│                     - consolidated_memories (pgvector)           │
│                     - factory_state                              │
│                     - dream_log                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Containers

| Container | Role | Model | Runs |
|-----------|------|-------|------|
| `db` | PostgreSQL 17 + pgvector | — | Always |
| `factory` | Generates tasks, manages factory state | OpenAI o4-mini | On interval (configurable, default 30s) |
| `robot` | Works tasks, saves memories, dreams | Claude Sonnet 4.6 | Continuously (LISTEN/NOTIFY) |
| `dashboard` | Web UI to observe the robot | — | Always (port 8000) |

## Communication

```
factory                          robot
   │                                │
   │  INSERT INTO tasks             │
   │  NOTIFY new_task ──────────────▶  LISTEN new_task
   │                                │  pick up task
   │                                │  work it
   │                                │  save episodic memory
   │                                │
   │                                │  after N steps → DREAM
   │                                │  consolidate, heal, forget
   │                                │
   │                                │  LISTEN again...
   │                                │
   └────────────────────────────────┘
            PostgreSQL
        (shared backbone)
```

- **Factory → Robot**: PostgreSQL `LISTEN`/`NOTIFY`. Factory inserts a task, Postgres tells the robot instantly. No polling, no message queue.
- **Robot → DB**: Direct writes for episodic memories, reads for working memory.
- **Dashboard → DB**: Read-only queries. Observes everything, changes nothing.

## Data flow per work step

```
1. Factory generates task → INSERT INTO tasks
2. Robot receives NOTIFY
3. Robot builds working memory:
   a. Recent steps (SQL: last 5 by timestamp)
   b. Station knowledge (SQL filter + pgvector rank)
   c. General principles (SQL: topic = 'general')
   d. Scars (SQL filter failures + pgvector rank)
4. Robot sends task + working memory to Claude Sonnet
5. Claude returns: tools chosen, action taken, reflection
6. Factory logic evaluates outcome (deterministic + random)
7. Robot saves episodic memory with embedding
8. Robot updates confidence of retrieved memories (reinforce or weaken)
9. Dashboard sees everything in real-time
```

## Project structure

```
dreamer-agent/
├── docs/                    # Planning & design docs (you are here)
│   ├── architecture.md
│   ├── memory-system.md
│   ├── dream-system.md
│   ├── factory.md
│   ├── robot.md
│   ├── dashboard.md
│   └── infrastructure.md
├── src/
│   ├── db.py                # PostgreSQL connection + schema
│   ├── memory.py            # Memory store (read/write/query)
│   ├── factory.py           # Factory simulation (o4-mini)
│   ├── robot.py             # Robot agent (Sonnet) + dream modes
│   └── dashboard.py         # FastAPI + HTML dashboard
├── docker-compose.yml
├── Dockerfile
├── Makefile                 # Scripts: make up, make logs, make reset
├── pyproject.toml           # UV project config
├── readme.md
└── .env.example             # API keys template
```

## Tech stack

| Component | Technology | Why |
|-----------|-----------|-----|
| Language | Python 3.12+ | Simple, fast to build |
| Package manager | UV | Fast, modern, lockfile |
| Robot brain | Claude Sonnet 4.6 (Anthropic SDK) | Best reasoning for decisions + reflection |
| Factory brain | OpenAI o4-mini | Cheap, fast, good enough for task generation |
| Database | PostgreSQL 17 + pgvector | Shared backbone: queue + vector search + state |
| Embeddings | OpenAI text-embedding-3-small | Cheap ($0.02/1M tokens), high quality |
| Dashboard | FastAPI + Jinja2 HTML | Lightweight, real-time capable |
| Orchestration | Docker Compose | One command to run everything |
| Scripts | Makefile | Standard, portable |

## Cost estimate

| Component | Per step | Per cycle (8 steps) | Per 100 cycles |
|-----------|----------|-------------------|----------------|
| Factory (o4-mini) | $0.0006 | $0.005 | $0.50 |
| Robot (Sonnet) | $0.012 | $0.10 | $10.00 |
| Embeddings | $0.00002 | $0.0002 | $0.02 |
| Micro-dreams | — | $0.01 | $1.00 |
| Dreams | — | $0.04 | $4.00 |
| Deep dreams (every 5 cycles) | — | — | $2.40 |
| **Total** | | | **~$18** |

## Success metrics

The experiment proves the concept if:

1. **Error repetition rate decreases** — the robot stops making the same mistakes
2. **Confidence stabilizes** — average confidence doesn't collapse over time
3. **Memory count stays bounded** — forgetting prevents infinite growth
4. **Cross-station learning works** — lessons from one station apply at others
5. **Dream vs no-dream comparison** — robot with dream mode outperforms robot without
