# Memory System

## Overview

The robot's memory mirrors the human brain's memory architecture. Three types of memory, each with a different purpose, lifespan, and retrieval method.

```
┌─────────────────────────────────────────────────────────┐
│  WORKING MEMORY (prefrontal cortex)                     │
│  Not stored. Assembled fresh before each task.          │
│  = recent steps + station knowledge + scars + general   │
│  Lives only in the LLM's context window.                │
└───────────────────────┬─────────────────────────────────┘
                        │ assembled from ↓
┌───────────────────────┴─────────────────────────────────┐
│  CONSOLIDATED MEMORY (neocortex)                        │
│  Organized by topic/station. Created by dream.          │
│  Long-lived. Decays slowly. Reinforced when used.       │
│  Table: consolidated_memories (with pgvector embeddings)│
└───────────────────────┬─────────────────────────────────┘
                        │ created from ↓
┌───────────────────────┴─────────────────────────────────┐
│  EPISODIC MEMORY (hippocampus)                          │
│  Raw experiences. One per task. Append-only during wake. │
│  Consumed by dream. Decays faster than consolidated.    │
│  Table: episodic_memories (with pgvector embeddings)    │
└─────────────────────────────────────────────────────────┘
```

## Episodic Memory

**What:** Raw experience log. Every task the robot does becomes one episodic memory.

**Brain analog:** Hippocampus — stores recent experiences before consolidation.

**Lifecycle:** Born during wake → consumed by dream → archived after consolidation.

### Schema

```sql
CREATE TABLE episodic_memories (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle         INTEGER NOT NULL,
    step          INTEGER NOT NULL,
    station       TEXT NOT NULL,
    task          TEXT NOT NULL,
    difficulty    FLOAT NOT NULL,
    tools_used    TEXT[] NOT NULL,
    action        TEXT NOT NULL,
    outcome       TEXT NOT NULL CHECK (outcome IN ('success', 'partial', 'failure')),
    outcome_detail TEXT,
    confidence    FLOAT NOT NULL DEFAULT 1.0,
    reflection    TEXT,
    timestamp     TIMESTAMPTZ NOT NULL DEFAULT now(),
    status        TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'dreamed', 'archived')),
    embedding     vector(1536)
);

CREATE INDEX idx_episodic_station ON episodic_memories(station);
CREATE INDEX idx_episodic_status ON episodic_memories(status);
CREATE INDEX idx_episodic_cycle ON episodic_memories(cycle);
CREATE INDEX idx_episodic_outcome ON episodic_memories(outcome);
CREATE INDEX idx_episodic_embedding ON episodic_memories
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

### Example row

```json
{
  "id": "a1b2c3d4-...",
  "cycle": 4,
  "step": 2,
  "station": "maintenance",
  "task": "Diagnose conveyor belt stuttering",
  "difficulty": 0.8,
  "tools_used": ["diagnostic", "multimeter"],
  "action": "Ran diagnostic scan first, identified PLC controller fault",
  "outcome": "success",
  "outcome_detail": "Correctly identified root cause on first attempt",
  "confidence": 0.85,
  "reflection": "Starting with diagnostic tool at maintenance works better than going mechanical first",
  "status": "active",
  "embedding": [0.023, -0.041, ...]
}
```

## Consolidated Memory

**What:** Post-dream knowledge. Lessons, principles, patterns — distilled from episodic memories.

**Brain analog:** Neocortex — long-term organized knowledge, stored by topic/region.

**Lifecycle:** Born during dream → reinforced or weakened during wake → pruned by future dreams.

### Schema

```sql
CREATE TABLE consolidated_memories (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content       TEXT NOT NULL,
    topic         TEXT NOT NULL,
    tags          TEXT[] NOT NULL DEFAULT '{}',
    type          TEXT NOT NULL CHECK (type IN ('lesson', 'insight', 'warning', 'procedure')),
    confidence    FLOAT NOT NULL DEFAULT 0.8,
    source_cycle  INTEGER NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    access_count  INTEGER NOT NULL DEFAULT 0,
    last_accessed TIMESTAMPTZ,
    status        TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'stale', 'archived')),
    embedding     vector(1536)
);

CREATE INDEX idx_consolidated_topic ON consolidated_memories(topic);
CREATE INDEX idx_consolidated_status ON consolidated_memories(status);
CREATE INDEX idx_consolidated_embedding ON consolidated_memories
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

### Memory types

| Type | Description | Example |
|------|-------------|---------|
| `lesson` | Learned from experience (usually from failures) | "Always scan before fastening at assembly" |
| `insight` | Cross-station pattern discovered during dream | "Assessment tools first at every station" |
| `warning` | Something to avoid | "Never skip diagnostic at maintenance — leads to misdiagnosis" |
| `procedure` | Step-by-step approach that works | "Maintenance: diagnostic → identify → verify with multimeter → act" |

### Example row

```json
{
  "id": "x9y8z7w6-...",
  "content": "At maintenance station: ALWAYS start with diagnostic tool. Skipping it led to misdiagnosis (cycle 3). Using it first found root cause quickly (cycle 4, 7, 12).",
  "topic": "maintenance",
  "tags": ["maintenance", "diagnostic", "troubleshooting", "procedure"],
  "type": "lesson",
  "confidence": 0.92,
  "source_cycle": 4,
  "access_count": 5,
  "last_accessed": "2026-04-10T10:30:00Z",
  "status": "active",
  "embedding": [-0.02, 0.05, ...]
}
```

## Working Memory

**What:** Not stored in DB. Assembled fresh before each task from the other two memory types.

**Brain analog:** Prefrontal cortex — holds what's relevant RIGHT NOW.

**Assembled from four sources:**

### 1. Recent steps (recency — prefrontal cortex)

```sql
SELECT step, station, task, outcome, reflection
FROM episodic_memories
WHERE cycle = $current_cycle
ORDER BY step DESC
LIMIT 5;
```

Pure SQL. No embeddings. Just "what did I just do?"

### 2. Station knowledge (topic + relevance — neocortex region)

```sql
SELECT content, type, confidence
FROM consolidated_memories
WHERE topic = $current_station AND status = 'active'
ORDER BY embedding <=> $task_embedding
LIMIT 5;
```

Topic filter (SQL) + vector rank (pgvector). "What do I know about THIS station that's relevant to THIS task?"

### 3. General principles (cross-cortical knowledge)

```sql
SELECT content, type, confidence
FROM consolidated_memories
WHERE topic = 'general' AND status = 'active'
ORDER BY confidence DESC;
```

Pure SQL. This is a small set — typically 3-8 memories. Load all of them.

### 4. Scars (emotional memory — amygdala)

```sql
SELECT task, action, outcome_detail, reflection
FROM episodic_memories
WHERE station = $current_station AND outcome = 'failure'
ORDER BY embedding <=> $task_embedding
LIMIT 3;
```

Topic filter (station + failure) + vector rank. "What went WRONG here in situations like this?"

### Assembled prompt

```
WORKING MEMORY:

[Recent steps — what just happened]
- Step 1: Inspected gears at quality → success
- Step 2: Fixed belt at maintenance → partial

[Station knowledge — what I know about assembly]
- Always scan alignment BEFORE fastening (lesson, conf: 0.95)
- Torque gauge prevents over-torque damage (lesson, conf: 0.8)
- Press tool needed for heavy components (procedure, conf: 0.7)

[General principles]
- Use assessment tool before action tool at every station (insight, conf: 0.85)

[Past failures at this station — don't repeat]
- Cycle 3: Cross-threaded valve because I skipped alignment scan
- Cycle 7: Over-torqued bolt, cracked housing

NEW TASK: Replace worn gasket at assembly station
Difficulty: 0.6
Available tools: wrench, scanner, press, torque_gauge
```

## Forgetting System

Memories are alive. They're born, reinforced, weakened, and eventually die.

### 1. Passive decay (every cycle, automatic)

```python
# Applied to ALL memories every cycle (before dream)
for memory in all_memories:
    if memory.outcome in ('failure', 'breakthrough'):
        # Emotional memories decay slower (amygdala protection)
        memory.confidence *= 0.98
    else:
        # Regular memories decay faster
        memory.confidence *= 0.93
```

### 2. Reinforcement (during wake, when retrieved)

```python
# After a task completes, update memories that were used
for memory in retrieved_memories:
    memory.access_count += 1
    memory.last_accessed = now()
    
    if task_outcome == 'success':
        # This memory helped — reinforce it
        memory.confidence = min(1.0, memory.confidence * 1.15)
    elif task_outcome == 'failure':
        # This memory didn't help — weaken it
        memory.confidence *= 0.7
```

### 3. Active pruning (during dream)

Dream explicitly reviews and forgets:
- `confidence < 0.35` → archived (below threshold)
- Contradicted by newer, higher-confidence memory → archived
- Redundant (covered by another memory) → merged, original archived
- One-time event with no general lesson → archived

### Memory lifecycle diagram

```
BORN (episodic, confidence=1.0)
  │
  ├── Each cycle: passive decay (×0.93 or ×0.98)
  ├── If retrieved + task succeeded: reinforced (×1.15)
  ├── If retrieved + task failed: weakened (×0.7)
  │
  ▼
DREAM consolidates → becomes consolidated memory
  │
  ├── Each cycle: passive decay
  ├── If retrieved + useful: reinforced
  ├── If contradicted by new experience: weakened
  │
  ▼
confidence < 0.35?
  │
  ├── YES → DREAM archives it (active forgetting)
  │         Still in DB for dashboard/analytics
  │         Gone from retrieval queries
  │
  └── NO → continues living, decaying, being reinforced
```

## Why this design

| Decision | Reason |
|----------|--------|
| Topic filter + vector search (not pure vector) | Brain activates a region first, then finds relevant memories within it |
| Emotional memories decay slower | Amygdala protects important memories (failures, breakthroughs) |
| Reinforcement on use | Spaced repetition — used memories survive, unused ones die |
| Active forgetting in dream | REM sleep actively prunes — not just passive decay |
| Episodic + consolidated separation | Hippocampus (raw) vs neocortex (organized) |
| No vector search for working memory recency | You don't vector-search "what just happened" — you just remember |
