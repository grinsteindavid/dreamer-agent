# Infrastructure

## Overview

Everything runs in Docker. Python uses UV for dependency management. Makefile provides all common commands.

## Docker Compose

```yaml
# docker-compose.yml

services:
  db:
    image: pgvector/pgvector:pg17
    environment:
      POSTGRES_DB: dreamer
      POSTGRES_USER: dreamer
      POSTGRES_PASSWORD: dreamer
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dreamer"]
      interval: 5s
      timeout: 5s
      retries: 5

  factory:
    build: .
    command: uv run python -m src.factory
    environment:
      - DATABASE_URL=postgresql://dreamer:dreamer@db:5432/dreamer
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - FACTORY_INTERVAL=${FACTORY_INTERVAL:-30}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  robot:
    build: .
    command: uv run python -m src.robot
    environment:
      - DATABASE_URL=postgresql://dreamer:dreamer@db:5432/dreamer
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - DREAM_ENABLED=${DREAM_ENABLED:-true}
      - MICRO_DREAM_INTERVAL=${MICRO_DREAM_INTERVAL:-3}
      - DREAM_INTERVAL=${DREAM_INTERVAL:-10}
      - DEEP_DREAM_INTERVAL=${DEEP_DREAM_INTERVAL:-50}
    depends_on:
      db:
        condition: service_healthy
      factory:
        condition: service_started
    restart: unless-stopped

  dashboard:
    build: .
    command: uv run uvicorn src.dashboard:app --host 0.0.0.0 --port 8000
    environment:
      - DATABASE_URL=postgresql://dreamer:dreamer@db:5432/dreamer
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  pgdata:
```

## Dockerfile

```dockerfile
FROM python:3.12-slim

# Install UV
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

# Copy dependency files first (cache layer)
COPY pyproject.toml uv.lock ./

# Install dependencies
RUN uv sync --frozen --no-dev

# Copy source code
COPY src/ src/
COPY templates/ templates/
COPY sql/ sql/

# Default command (overridden by docker-compose)
CMD ["uv", "run", "python", "-m", "src.robot"]
```

## UV project config

```toml
# pyproject.toml

[project]
name = "dreamer-agent"
version = "0.1.0"
description = "Autonomous factory robot with dream-mode memory consolidation"
requires-python = ">=3.12"
dependencies = [
    "anthropic>=0.52.0",
    "openai>=1.30.0",
    "psycopg[binary]>=3.2.0",
    "fastapi>=0.115.0",
    "uvicorn>=0.32.0",
    "jinja2>=3.1.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

## Database schema

```sql
-- sql/init.sql

CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Factory task queue
CREATE TABLE tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station         TEXT NOT NULL,
    task            TEXT NOT NULL,
    difficulty      FLOAT NOT NULL,
    context         TEXT,
    optimal_tools   TEXT[] NOT NULL,
    category        TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'in_progress', 'completed', 'failed')),
    outcome         TEXT CHECK (outcome IN ('success', 'partial', 'failure')),
    outcome_detail  TEXT,
    score           FLOAT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    cycle           INTEGER,
    step            INTEGER
);

-- Episodic memories (hippocampus)
CREATE TABLE episodic_memories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle           INTEGER NOT NULL,
    step            INTEGER NOT NULL,
    station         TEXT NOT NULL,
    task            TEXT NOT NULL,
    difficulty      FLOAT NOT NULL,
    tools_used      TEXT[] NOT NULL,
    action          TEXT NOT NULL,
    outcome         TEXT NOT NULL CHECK (outcome IN ('success', 'partial', 'failure')),
    outcome_detail  TEXT,
    confidence      FLOAT NOT NULL DEFAULT 1.0,
    reflection      TEXT,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          TEXT NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'dreamed', 'archived')),
    embedding       vector(1536)
);

-- Consolidated memories (neocortex)
CREATE TABLE consolidated_memories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content         TEXT NOT NULL,
    topic           TEXT NOT NULL,
    tags            TEXT[] NOT NULL DEFAULT '{}',
    type            TEXT NOT NULL CHECK (type IN ('lesson', 'insight', 'warning', 'procedure')),
    confidence      FLOAT NOT NULL DEFAULT 0.8,
    source_cycle    INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    access_count    INTEGER NOT NULL DEFAULT 0,
    last_accessed   TIMESTAMPTZ,
    status          TEXT NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'stale', 'archived')),
    embedding       vector(1536)
);

-- Factory state
CREATE TABLE factory_state (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station         TEXT NOT NULL,
    property        TEXT NOT NULL,
    value           FLOAT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(station, property)
);

-- Dream log
CREATE TABLE dream_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle           INTEGER NOT NULL,
    dream_type      TEXT NOT NULL CHECK (dream_type IN ('micro', 'dream', 'deep')),
    started_at      TIMESTAMPTZ NOT NULL,
    finished_at     TIMESTAMPTZ,
    report          JSONB NOT NULL DEFAULT '{}',
    tokens_used     INTEGER,
    cost_usd        FLOAT
);

-- Robot state
CREATE TABLE robot_state (
    key             TEXT PRIMARY KEY,
    value           TEXT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Initial robot state
INSERT INTO robot_state (key, value) VALUES
    ('cycle', '1'),
    ('step_count', '0'),
    ('dreams_completed', '0'),
    ('deep_dreams_completed', '0'),
    ('status', 'idle');

-- Initial factory state
INSERT INTO factory_state (station, property, value) VALUES
    ('assembly', 'equipment_wear', 0.0),
    ('assembly', 'staffing_level', 0.85),
    ('assembly', 'incident_active', 0),
    ('assembly', 'shift', 1),
    ('assembly', 'tasks_since_maintenance', 0),
    ('quality', 'equipment_wear', 0.0),
    ('quality', 'staffing_level', 0.90),
    ('quality', 'incident_active', 0),
    ('quality', 'shift', 1),
    ('quality', 'tasks_since_maintenance', 0),
    ('packaging', 'equipment_wear', 0.0),
    ('packaging', 'staffing_level', 0.85),
    ('packaging', 'incident_active', 0),
    ('packaging', 'shift', 1),
    ('packaging', 'tasks_since_maintenance', 0),
    ('maintenance', 'equipment_wear', 0.0),
    ('maintenance', 'staffing_level', 0.80),
    ('maintenance', 'incident_active', 0),
    ('maintenance', 'shift', 1),
    ('maintenance', 'tasks_since_maintenance', 0),
    ('inventory', 'equipment_wear', 0.0),
    ('inventory', 'staffing_level', 0.95),
    ('inventory', 'incident_active', 0),
    ('inventory', 'shift', 1),
    ('inventory', 'tasks_since_maintenance', 0);

-- Indexes
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_episodic_station ON episodic_memories(station);
CREATE INDEX idx_episodic_status ON episodic_memories(status);
CREATE INDEX idx_episodic_cycle ON episodic_memories(cycle);
CREATE INDEX idx_episodic_outcome ON episodic_memories(outcome);
CREATE INDEX idx_consolidated_topic ON consolidated_memories(topic);
CREATE INDEX idx_consolidated_status ON consolidated_memories(status);
CREATE INDEX idx_factory_station ON factory_state(station);

-- Vector indexes (created after data exists, using ivfflat)
-- These will be created by the application after initial data is inserted
-- CREATE INDEX idx_episodic_embedding ON episodic_memories
--     USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
-- CREATE INDEX idx_consolidated_embedding ON consolidated_memories
--     USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

## Makefile

```makefile
# Makefile

.PHONY: up down logs reset status build shell db dream

# === Main commands ===

up: ## Start all services
	docker compose up -d
	@echo "Dashboard: http://localhost:8000"

down: ## Stop all services
	docker compose down

build: ## Rebuild images
	docker compose build

reset: ## Stop everything, delete data, start fresh
	docker compose down -v
	docker compose up -d
	@echo "Fresh start. Dashboard: http://localhost:8000"

# === Monitoring ===

logs: ## Show all logs (follow)
	docker compose logs -f

logs-robot: ## Show robot logs
	docker compose logs -f robot

logs-factory: ## Show factory logs
	docker compose logs -f factory

logs-dream: ## Show dream-related logs
	docker compose logs -f robot | grep -i dream

status: ## Show container status
	docker compose ps

# === Database ===

db: ## Open psql shell
	docker compose exec db psql -U dreamer dreamer

db-memories: ## Show consolidated memories
	docker compose exec db psql -U dreamer dreamer -c \
		"SELECT topic, type, confidence, LEFT(content, 80) FROM consolidated_memories WHERE status='active' ORDER BY topic, confidence DESC;"

db-tasks: ## Show recent tasks
	docker compose exec db psql -U dreamer dreamer -c \
		"SELECT station, outcome, score, LEFT(task, 60) FROM tasks ORDER BY completed_at DESC LIMIT 10;"

db-dreams: ## Show dream log
	docker compose exec db psql -U dreamer dreamer -c \
		"SELECT cycle, dream_type, report->>'summary' as summary FROM dream_log ORDER BY started_at DESC LIMIT 10;"

# === Development ===

shell: ## Open shell in robot container
	docker compose exec robot /bin/bash

test-factory: ## Run factory once (generate 1 task)
	docker compose exec factory uv run python -c "from src.factory import generate_one_task; import asyncio; asyncio.run(generate_one_task())"

# === Configuration ===

dream-off: ## Restart robot with dream mode disabled
	DREAM_ENABLED=false docker compose up -d robot
	@echo "Robot restarted with dream mode OFF (control group)"

dream-on: ## Restart robot with dream mode enabled
	DREAM_ENABLED=true docker compose up -d robot
	@echo "Robot restarted with dream mode ON"

fast: ## Run factory at 10s intervals (faster testing)
	FACTORY_INTERVAL=10 docker compose up -d factory
	@echo "Factory now generating tasks every 10s"

slow: ## Run factory at 60s intervals (normal pace)
	FACTORY_INTERVAL=60 docker compose up -d factory
	@echo "Factory now generating tasks every 60s"

help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-15s\033[0m %s\n", $$1, $$2}'

.DEFAULT_GOAL := help
```

## Environment variables

```bash
# .env.example

# Required
ANTHROPIC_API_KEY=sk-ant-...          # Claude Sonnet for robot brain
OPENAI_API_KEY=sk-...                 # o4-mini for factory + embeddings

# Optional (defaults shown)
FACTORY_INTERVAL=30                   # Seconds between task generation
DREAM_ENABLED=true                    # Enable/disable dream mode
MICRO_DREAM_INTERVAL=3               # Steps between micro-dreams
DREAM_INTERVAL=10                     # Steps between regular dreams
DEEP_DREAM_INTERVAL=50               # Steps between deep dreams
```

## Project file structure (final)

```
dreamer-agent/
├── docs/                         # Design & planning docs
│   ├── architecture.md
│   ├── memory-system.md
│   ├── dream-system.md
│   ├── factory.md
│   ├── robot.md
│   ├── dashboard.md
│   └── infrastructure.md
├── sql/
│   └── init.sql                  # Database schema + initial data
├── src/
│   ├── __init__.py
│   ├── db.py                     # PostgreSQL connection pool
│   ├── memory.py                 # Memory store (episodic + consolidated)
│   ├── embeddings.py             # OpenAI embedding wrapper
│   ├── factory.py                # Factory simulation (o4-mini)
│   ├── robot.py                  # Robot agent (Sonnet) + dream
│   ├── dream.py                  # Dream logic (micro, regular, deep)
│   └── dashboard.py              # FastAPI + API endpoints
├── templates/
│   └── dashboard.html            # Single HTML dashboard
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── pyproject.toml                # UV project config
├── .env.example
├── .gitignore
└── readme.md
```

## Git ignore

```gitignore
# .gitignore
.env
__pycache__/
*.pyc
.venv/
uv.lock
*.egg-info/
```

## Quick start

```bash
# 1. Clone and configure
cp .env.example .env
# Edit .env with your API keys

# 2. Start everything
make up

# 3. Watch the robot work
open http://localhost:8000

# 4. Monitor logs
make logs-robot

# 5. Check memories
make db-memories

# 6. Run A/B test
make dream-off    # control group
make reset        # fresh start
make dream-on     # experiment group
```
