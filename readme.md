# Dreamer Agent

An autonomous factory worker robot with dream-mode memory consolidation — inspired by Morpheus (The Sandman), the human sleep cycle, and Anthropic's `autoDream` architecture.

## What this proves

That a **dream/wake cycle with self-healing memory** can sustain long-running autonomous AI. The robot works in a simulated factory, makes decisions, learns from mistakes, sleeps (consolidates memories), and wakes up smarter.

## Architecture

```
Factory (o4-mini)          Robot (Claude Sonnet 4.6)       Dashboard (FastAPI)
  │ generates tasks           │ works tasks                   │ observes
  │                           │ saves episodic memories        │ read-only
  │   PG NOTIFY ──────────▶  │ dreams (consolidates)          │
  │                           │                                │
  └───────────────────────────┴────────────────────────────────┘
                              PostgreSQL + pgvector
```

## Memory (mirrors the human brain)

| Layer | Brain analog | Retrieval |
|-------|-------------|-----------|
| **Working memory** | Prefrontal cortex | Assembled fresh per task (not stored) |
| **Episodic memory** | Hippocampus | Topic filter (SQL) + vector rank (pgvector) |
| **Consolidated memory** | Neocortex | Organized by station/topic |
| **Scars** | Amygdala | Past failures, weighted by emotional salience |

## Dream (mirrors human sleep)

| Layer | Brain analog | Frequency |
|-------|-------------|-----------|
| **Micro-dream** | NREM Stage 1-2 (light sleep) | Every 3 steps |
| **Dream** | NREM Stage 3 (deep sleep) | Every 10 steps |
| **Deep dream** | REM (pattern finding + forgetting) | Every 50 steps |

## Quick start

```bash
cp .env.example .env        # Add your API keys
make up                     # Start everything
open http://localhost:8000   # Watch the robot
make logs-robot             # Monitor logs
```

## A/B test (prove dream mode works)

```bash
make up                     # Dream ON — observe 100 cycles
make dream-off && make reset # Dream OFF — observe 100 cycles
# Compare error repetition rate, confidence curves, success rates
```

## Tech stack

- **Robot brain:** Claude Sonnet 4.6 (Anthropic SDK)
- **Factory:** OpenAI o4-mini
- **Database:** PostgreSQL 17 + pgvector
- **Embeddings:** OpenAI text-embedding-3-small
- **Dashboard:** FastAPI + Jinja2 + Chart.js
- **Infra:** Docker Compose, UV, Makefile

## Docs

Detailed design docs in [docs/](docs/):

- [Architecture](docs/architecture.md) — system overview, containers, data flow
- [Memory System](docs/memory-system.md) — episodic, consolidated, working memory, forgetting
- [Dream System](docs/dream-system.md) — micro-dream, dream, deep dream
- [Factory](docs/factory.md) — stations, tasks, hidden rules, state
- [Robot](docs/robot.md) — wake mode, decision making, reflection
- [Dashboard](docs/dashboard.md) — API endpoints, UI layout
- [Infrastructure](docs/infrastructure.md) — Docker, UV, Makefile, schema
