# Dashboard

## Overview

A FastAPI micro-API + simple HTML dashboard to observe the robot in real-time. Read-only — it watches everything but changes nothing.

## API endpoints

### Status

```
GET /api/status
```

Returns current system state:
```json
{
  "cycle": 12,
  "total_steps": 96,
  "dreams_completed": 9,
  "deep_dreams_completed": 1,
  "robot_status": "working",
  "current_station": "assembly",
  "factory_uptime": "4h 32m",
  "memory_stats": {
    "episodic_active": 12,
    "episodic_dreamed": 72,
    "episodic_archived": 12,
    "consolidated_active": 18,
    "consolidated_stale": 3,
    "consolidated_archived": 7
  }
}
```

### Tasks

```
GET /api/tasks?limit=20&status=completed
```

Recent tasks with outcomes:
```json
{
  "tasks": [
    {
      "id": "uuid",
      "station": "assembly",
      "task": "Mount pressure valve on manifold B-7",
      "difficulty": 0.5,
      "tools_used": ["scanner", "wrench", "torque_gauge"],
      "outcome": "success",
      "score": 0.78,
      "cycle": 12,
      "step": 3,
      "completed_at": "2026-04-10T14:30:00Z"
    }
  ]
}
```

### Memories

```
GET /api/memories/episodic?station=assembly&status=active&limit=20
GET /api/memories/consolidated?topic=assembly&status=active
GET /api/memories/consolidated?topic=general
```

### Dream log

```
GET /api/dreams?limit=10
```

```json
{
  "dreams": [
    {
      "id": "uuid",
      "cycle": 10,
      "dream_type": "dream",
      "started_at": "2026-04-10T14:25:00Z",
      "finished_at": "2026-04-10T14:25:12Z",
      "report": {
        "consolidated_count": 3,
        "healed_count": 1,
        "forgotten_count": 2,
        "summary": "Merged 3 assembly experiences into 1 lesson. Healed contradiction about torque settings. Archived 2 stale quality memories."
      },
      "tokens_used": 2400,
      "cost_usd": 0.04
    }
  ]
}
```

### Performance metrics

```
GET /api/metrics
```

```json
{
  "success_rate_by_cycle": [
    {"cycle": 1, "success": 0.37, "partial": 0.25, "failure": 0.38},
    {"cycle": 5, "success": 0.62, "partial": 0.25, "failure": 0.13},
    {"cycle": 10, "success": 0.75, "partial": 0.18, "failure": 0.07}
  ],
  "success_rate_by_station": {
    "assembly": 0.72,
    "quality": 0.80,
    "maintenance": 0.65,
    "packaging": 0.78,
    "inventory": 0.85
  },
  "error_repetition_rate": 0.12,
  "avg_confidence": 0.74,
  "memory_health": 0.82,
  "total_cost_usd": 8.42
}
```

### Factory state

```
GET /api/factory/state
```

```json
{
  "stations": {
    "assembly": {
      "equipment_wear": 0.34,
      "staffing_level": 0.8,
      "incident_active": false,
      "shift": 1,
      "tasks_since_maintenance": 7
    }
  }
}
```

## HTML dashboard

Single-page HTML served by FastAPI using Jinja2 templates. Polls API every 5 seconds for updates.

### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  DREAMER AGENT — Factory Dashboard                    🟢 Live│
├──────────────┬──────────────────────────────────────────────┤
│              │                                              │
│  STATUS      │  PERFORMANCE CHART                           │
│  Cycle: 12   │  [line chart: success rate over cycles]      │
│  Step: 96    │                                              │
│  Dreams: 9   │  x-axis: cycle number                        │
│  Mode: WAKE  │  y-axis: success/partial/failure rates       │
│              │  Shows improvement over time                  │
│  STATION     │                                              │
│  Assembly    ├──────────────────────────────────────────────┤
│              │                                              │
│  CONFIDENCE  │  RECENT TASKS                                │
│  Avg: 0.74   │  ┌─────────────────────────────────────────┐ │
│              │  │ ✓ Assembly: Mount valve → success (0.78) │ │
│  COST        │  │ △ Quality: Inspect batch → partial (0.45)│ │
│  $8.42       │  │ ✗ Maint: Diagnose belt → failure (0.22) │ │
│              │  │ ✓ Assembly: Replace gasket → success     │ │
│              │  └─────────────────────────────────────────┘ │
├──────────────┼──────────────────────────────────────────────┤
│              │                                              │
│  MEMORY      │  DREAM LOG                                   │
│  STATS       │  ┌─────────────────────────────────────────┐ │
│              │  │ 🌙 Dream (cycle 10):                     │ │
│  Episodic:   │  │   Consolidated 3, Healed 1, Forgot 2    │ │
│  Active: 12  │  │   "Merged assembly scan-first lessons"   │ │
│  Dreamed: 72 │  │                                         │ │
│  Archived: 12│  │ 💤 Micro-dream (step 93):               │ │
│              │  │   "Scanner helped at quality — remember"  │ │
│  Consolid:   │  │                                         │ │
│  Active: 18  │  │ 🌑 Deep dream (cycle 5):                │ │
│  Stale: 3    │  │   "Found cross-station pattern: assess   │ │
│              │  │    before acting applies everywhere"      │ │
│              │  └─────────────────────────────────────────┘ │
├──────────────┴──────────────────────────────────────────────┤
│                                                             │
│  CONSOLIDATED MEMORIES (browsable)                          │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ [Assembly] [Maintenance] [Quality] [Packaging] [General]││
│  │                                                         ││
│  │ Assembly (5 active):                                    ││
│  │ • Scan alignment BEFORE fastening (conf: 0.95) ████████ ││
│  │ • Torque gauge prevents overtorque (conf: 0.80) ██████  ││
│  │ • Press needed for heavy components (conf: 0.70) █████  ││
│  │                                                         ││
│  │ General (3 active):                                     ││
│  │ • Assess before acting at every station (conf: 0.85)    ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  FACTORY STATE                                              │
│  ┌─────────┬──────┬──────┬──────┬──────┬──────┐           │
│  │ Station │ Wear │Staff │Incid │Shift │ Last │           │
│  │ Assemb. │ 34%  │ 80%  │  —   │  1   │  7   │           │
│  │ Quality │ 12%  │ 90%  │  —   │  1   │  3   │           │
│  │ Maint.  │ 67%  │ 70%  │  ⚠️  │  1   │  14  │           │
│  │ Packag. │ 23%  │ 85%  │  —   │  1   │  5   │           │
│  │ Invent. │  8%  │ 95%  │  —   │  1   │  2   │           │
│  └─────────┴──────┴──────┴──────┴──────┴──────┘           │
└─────────────────────────────────────────────────────────────┘
```

## Tech

- **FastAPI** — API + serves HTML
- **Jinja2** — HTML templates
- **Vanilla JS** — polling, no framework
- **Chart.js** (CDN) — performance charts
- No build step. No npm. Just Python + HTML.

## File structure

```python
# dashboard.py — single file

from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates

app = FastAPI(title="Dreamer Agent Dashboard")
templates = Jinja2Templates(directory="templates")

@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
    return templates.TemplateResponse("dashboard.html", {"request": request})

@app.get("/api/status")
async def status(): ...

@app.get("/api/tasks")
async def tasks(limit: int = 20, status: str = None): ...

@app.get("/api/memories/{memory_type}")
async def memories(memory_type: str, topic: str = None): ...

@app.get("/api/dreams")
async def dreams(limit: int = 10): ...

@app.get("/api/metrics")
async def metrics(): ...

@app.get("/api/factory/state")
async def factory_state(): ...
```

## Templates

```
templates/
└── dashboard.html    # Single HTML file with embedded CSS + JS
```

One HTML file. Inline CSS. Vanilla JS polling every 5s. Chart.js from CDN for the performance graph. No build step.
