# Dream System

## Overview

The dream system runs between active work periods, processing raw episodic memories into consolidated knowledge. It mirrors the human brain's NREM/REM sleep cycle with three layers of increasing depth.

```
Work → Micro-dream → Work → Work → Micro-dream → Work → ... → DREAM → ... → DEEP DREAM
  1       2-3          4      5       6-7          8          every 8-10     every 40-50
```

## Three dream layers

### Layer 1: Micro-dream (NREM Stage 1-2 — light sleep)

**Brain analog:** Light sleep. Quick filter: what just happened? Anything urgent?

**When:** Every 2-3 work steps.

**What it does:**
- Reviews only the last 2-3 episodic memories
- Quick pattern check: did something fail? Is there an immediate lesson?
- Saves to a `recent_lessons` buffer (small, always loaded into working memory)
- Does NOT touch consolidated memories
- Does NOT do full consolidation

**Cost:** ~$0.01 per micro-dream (short prompt, short response)

**Prompt to Claude:**

```
You are in MICRO-DREAM mode. Quick reflection only.

Review these last 2-3 experiences:
[recent episodic memories]

Questions to answer:
1. Did anything fail? If so, what's the immediate lesson?
2. Is there a pattern between these steps?
3. Any urgent correction the robot should apply RIGHT NOW?

Return JSON:
{
  "lesson": "one-line lesson or null if nothing notable",
  "urgency": "high" | "low" | "none",
  "applies_to": "station name or 'general'"
}
```

**Example output:**

```json
{
  "lesson": "Skipped scanner at assembly again — failed. MUST scan first.",
  "urgency": "high",
  "applies_to": "assembly"
}
```

### Layer 2: Dream (NREM Stage 3 — deep sleep)

**Brain analog:** Deep/slow-wave sleep. Memory stabilization. Moves memories from hippocampus to neocortex.

**When:** Every 8-10 work steps.

**What it does:**
- Loads all episodic memories since last dream
- Loads existing consolidated memories for relevant topics
- Processes PER TOPIC (not all at once):
  1. Group episodic by station
  2. For each station: consolidate, heal contradictions, compress
  3. One Claude call per topic/station
- Updates consolidated memories in pgvector
- Marks processed episodic as `dreamed`
- Applies confidence decay to all memories

**Cost:** ~$0.03-0.05 per dream (3-5 small calls, one per topic)

**Prompt to Claude (per topic):**

```
You are in DREAM mode. Processing memories for station: ASSEMBLY.
Current cycle: 12.

## RECENT EPISODIC MEMORIES (assembly, since last dream)
[episodic memories for this station]

## EXISTING CONSOLIDATED KNOWLEDGE (assembly)
[consolidated memories for this station]

## OVERLAP (last 5 dreamed episodic for continuity)
[recent dreamed memories to prevent gaps]

Perform these operations:

CONSOLIDATE: Merge similar episodic experiences into knowledge.
HEAL: Find contradictions. Keep most recent/reliable. Lower confidence of conflicting.
COMPRESS: Turn verbose experiences into concise lessons.
FORGET: Mark confidence < 0.35 as "stale". Remove redundant memories.
REINFORCE: If new experiences confirm existing knowledge, boost its confidence.

Return JSON:
{
  "memories": [
    {
      "id": "existing-uuid or null for new",
      "content": "concise knowledge statement",
      "topic": "assembly",
      "tags": ["relevant", "tags"],
      "type": "lesson|insight|warning|procedure",
      "confidence": 0.0-1.0,
      "status": "active|stale"
    }
  ],
  "forgotten": [
    {
      "id": "memory-uuid",
      "reason": "why this was forgotten"
    }
  ],
  "report": {
    "consolidated_count": 0,
    "healed_count": 0,
    "forgotten_count": 0,
    "summary": "brief narrative"
  }
}
```

### Layer 3: Deep dream (REM — pattern finding + active forgetting)

**Brain analog:** REM sleep. Integrates across domains. Finds creative connections. Actively forgets.

**When:** Every 40-50 work steps (roughly every 5 regular dream cycles).

**What it does:**
- Reviews ALL consolidated memories (all topics)
- Looks for cross-station patterns and general principles
- Creates/updates `topic = 'general'` memories
- Aggressive pruning: removes stale, redundant, low-confidence memories
- Rebuilds the "general principles" layer
- Quality check: ensures all topics are covered, no gaps

**Cost:** ~$0.10-0.15 per deep dream (one large call across all topics)

**Prompt to Claude:**

```
You are in DEEP DREAM mode. Full review across all knowledge.
Current cycle: 50.

## ALL CONSOLIDATED MEMORIES (by topic)

### Assembly
[assembly consolidated memories]

### Maintenance
[maintenance consolidated memories]

### Quality
[quality consolidated memories]

### Packaging
[packaging consolidated memories]

### General
[existing general principles]

## RECENT DREAM REPORTS
[summaries from last 5 dreams — what was consolidated, healed, forgotten]

Perform these operations:

CROSS-STATION PATTERNS: Find principles that apply across multiple stations.
Create or update 'general' topic memories.

AGGRESSIVE PRUNE: Review ALL memories:
- confidence < 0.35 → archive
- Redundant (covered by a better memory) → archive
- Contradicts a higher-confidence memory → archive
- One-time event with no general applicability → archive

QUALITY CHECK: Are there gaps? Stations with few memories?
Flag anything concerning.

REBUILD GENERAL: Rewrite the 'general' topic to reflect
current cross-station knowledge.

Return JSON:
{
  "updated_memories": [...],
  "new_general_principles": [...],
  "archived": [{"id": "...", "reason": "..."}],
  "quality_report": {
    "memory_count_by_topic": {"assembly": 5, ...},
    "gaps_detected": ["..."],
    "health_score": 0.0-1.0
  },
  "report": {
    "patterns_found": 0,
    "archived_count": 0,
    "summary": "narrative"
  }
}
```

## Dream scheduling

```python
MICRO_DREAM_INTERVAL = 3    # every 3 steps
DREAM_INTERVAL = 10         # every 10 steps
DEEP_DREAM_INTERVAL = 50    # every 50 steps

after_each_step:
    step_count += 1
    
    if step_count % MICRO_DREAM_INTERVAL == 0:
        run_micro_dream(last_n=3)
    
    if step_count % DREAM_INTERVAL == 0:
        run_dream()
    
    if step_count % DEEP_DREAM_INTERVAL == 0:
        run_deep_dream()
```

## Overlap window (preventing gaps)

Each dream includes the last 5 `dreamed` episodic memories from the previous dream cycle. This ensures continuity between dreams and catches patterns that span dream boundaries.

```sql
-- Active episodic (new, not yet dreamed)
SELECT * FROM episodic_memories
WHERE status = 'active' AND station = $station;

-- Overlap from previous dream (continuity)
SELECT * FROM episodic_memories
WHERE status = 'dreamed' AND station = $station
ORDER BY timestamp DESC
LIMIT 5;
```

## Topic-batched consolidation

Dreams process memories PER TOPIC, not all at once. This prevents overflow and mirrors how the brain consolidates within specific regions:

```
DREAM starts
  │
  ├── Get unique stations from active episodic memories
  │   → ['assembly', 'maintenance', 'quality']
  │
  ├── For 'assembly':
  │   Load episodic (assembly) + consolidated (assembly) + overlap
  │   → Claude call → updated consolidated for assembly
  │
  ├── For 'maintenance':
  │   Load episodic (maintenance) + consolidated (maintenance) + overlap
  │   → Claude call → updated consolidated for maintenance
  │
  ├── For 'quality':
  │   Load episodic (quality) + consolidated (quality) + overlap
  │   → Claude call → updated consolidated for quality
  │
  └── Mark all processed episodic as 'dreamed'
      Apply confidence decay to all memories
```

## Dream log

Every dream writes a log entry for the dashboard:

```sql
CREATE TABLE dream_log (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle       INTEGER NOT NULL,
    dream_type  TEXT NOT NULL CHECK (dream_type IN ('micro', 'dream', 'deep')),
    started_at  TIMESTAMPTZ NOT NULL,
    finished_at TIMESTAMPTZ NOT NULL,
    report      JSONB NOT NULL,
    tokens_used INTEGER,
    cost_usd    FLOAT
);
```

## Confidence decay application

After each dream cycle, apply passive decay to ALL memories:

```sql
-- Emotional memories (failures/breakthroughs) decay slower
UPDATE episodic_memories
SET confidence = confidence * 0.98
WHERE status = 'active'
  AND outcome IN ('failure');

-- Regular memories decay faster
UPDATE episodic_memories
SET confidence = confidence * 0.93
WHERE status = 'active'
  AND outcome NOT IN ('failure');

-- Same for consolidated
UPDATE consolidated_memories
SET confidence = confidence * 0.97
WHERE status = 'active';
```
