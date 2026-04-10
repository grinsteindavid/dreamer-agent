# Robot Agent

## Overview

The robot is the core autonomous agent. It receives tasks from the factory, makes decisions using Claude Sonnet 4.6, saves episodic memories, and periodically enters dream mode to consolidate knowledge.

The robot speaks and thinks with the personality of Morpheus — quiet wisdom, precision, occasional poetic reference to dreams and waking.

## Wake mode — the work loop

```
LISTEN for new_task (PostgreSQL NOTIFY)
        │
        ▼
   Receive task
        │
        ▼
   Build working memory
   ├── Recent steps (SQL: last 5)
   ├── Station knowledge (SQL + pgvector)
   ├── General principles (SQL)
   ├── Scars (SQL + pgvector)
   └── Micro-dream lessons (if any)
        │
        ▼
   Send to Claude Sonnet 4.6
   (task + working memory + available tools)
        │
        ▼
   Receive decision:
   ├── tools_chosen
   ├── reasoning
   ├── action_plan
   └── reflection
        │
        ▼
   Factory evaluates outcome
   (deterministic + random)
        │
        ▼
   Save episodic memory
   ├── Task, tools, action, outcome
   ├── Generate embedding (OpenAI)
   └── INSERT INTO episodic_memories
        │
        ▼
   Update retrieved memories
   ├── Success → reinforce (confidence × 1.15)
   └── Failure → weaken (confidence × 0.7)
        │
        ▼
   Check dream schedule
   ├── step % 3 == 0 → micro-dream
   ├── step % 10 == 0 → dream
   └── step % 50 == 0 → deep dream
        │
        ▼
   LISTEN again
```

## System prompt

```
You are Morpheus — a factory worker robot with persistent memory.

You work in a factory with 5 stations: assembly, quality, packaging, maintenance, inventory.
Each station has specific tools available. You must choose which tools to use and in what order.

You learn from experience. Your memories — both recent and from past dream cycles — are provided below.
Use them to make better decisions. Reference what you've learned when relevant.

You speak with quiet precision. You are thoughtful and concise.

## Available tools at {station}
{tools_list}

## Working Memory

### Recent steps (what just happened)
{recent_steps}

### Station knowledge (what you know about {station})
{station_knowledge}

### General principles (universal lessons)
{general_principles}

### Past failures here (don't repeat these)
{scars}

### Micro-dream lessons (urgent recent insights)
{micro_lessons}
```

## Decision prompt (per task)

```
NEW TASK at {station} station:
{task_description}
Difficulty: {difficulty}
Context: {context}

Available tools: {tools}

Decide:
1. Which tools will you use and in what order?
2. What is your action plan?
3. Why this approach? (reference your memories if relevant)

Return JSON:
{
  "tools_chosen": ["tool1", "tool2"],
  "tool_order": ["first tool", "second tool"],
  "action": "what you will do, step by step",
  "reasoning": "why this approach, referencing memories",
  "confidence": 0.0-1.0,
  "memory_references": ["which memories influenced this decision"]
}
```

## Example decision

**Task:** "Diagnose intermittent stuttering on conveyor belt line 3. Error code E-47."

**Working memory loaded:**
- Station knowledge: "ALWAYS start with diagnostic tool at maintenance (conf: 0.92)"
- Scar: "Cycle 3: Skipped diagnostic, misdiagnosed as mechanical when it was PLC"
- General: "Use assessment tool before action tool at every station (conf: 0.85)"

**Robot's response:**
```json
{
  "tools_chosen": ["diagnostic", "multimeter"],
  "tool_order": ["diagnostic", "multimeter"],
  "action": "Run diagnostic scan first to read error code E-47 and identify subsystem. Then use multimeter to verify electrical readings on the flagged component.",
  "reasoning": "Past experience taught me to always start with diagnostic at maintenance. I once skipped it and misdiagnosed a PLC issue as mechanical (cycle 3). The general principle of 'assess before acting' also applies here.",
  "confidence": 0.8,
  "memory_references": ["maintenance-diagnostic-first", "general-assess-before-acting"]
}
```

## Reflection after outcome

After the factory evaluates the outcome, the robot reflects:

```
Your task outcome: {outcome}
Detail: {outcome_detail}
Score: {score}

Reflect briefly:
1. What worked or didn't work?
2. What would you do differently?
3. Is this a lesson worth remembering?

Return JSON:
{
  "reflection": "one-line reflection",
  "lesson_learned": "specific lesson or null",
  "should_remember": true/false
}
```

## Memory reinforcement

After each task, update the confidence of memories that were retrieved:

```python
async def reinforce_memories(retrieved_memory_ids: list, outcome: str):
    """Update confidence of memories used in this decision."""
    if outcome == "success":
        # These memories helped — reinforce
        await db.execute("""
            UPDATE consolidated_memories
            SET confidence = LEAST(1.0, confidence * 1.15),
                access_count = access_count + 1,
                last_accessed = now()
            WHERE id = ANY($1)
        """, retrieved_memory_ids)
    
    elif outcome == "failure":
        # These memories didn't help — weaken
        await db.execute("""
            UPDATE consolidated_memories
            SET confidence = confidence * 0.7,
                access_count = access_count + 1,
                last_accessed = now()
            WHERE id = ANY($1)
        """, retrieved_memory_ids)
```

## Robot run loop

```python
async def robot_loop():
    """Main robot loop — listen for tasks, work, dream."""
    conn = await connect_db()
    step_count = 0
    cycle = await get_current_cycle()
    
    # Subscribe to task notifications
    await conn.execute("LISTEN new_task")
    
    print(f"Morpheus awakens... (Cycle {cycle})")
    
    while True:
        # Wait for task
        notification = await conn.notifies.get()
        task_id = notification.payload
        
        # Claim task
        task = await claim_task(task_id)
        if not task:
            continue
        
        step_count += 1
        
        # Build working memory
        working_memory = await build_working_memory(
            station=task["station"],
            task_text=task["task"],
            cycle=cycle
        )
        
        # Make decision (Claude Sonnet)
        decision = await make_decision(task, working_memory)
        
        # Factory evaluates outcome
        outcome = evaluate_outcome(
            station=task["station"],
            task=task,
            tools_used=decision["tools_chosen"],
            factory_state=await get_factory_state(task["station"])
        )
        
        # Get reflection (Claude Sonnet)
        reflection = await reflect(task, decision, outcome)
        
        # Save episodic memory
        await save_episodic_memory(
            cycle=cycle,
            step=step_count,
            station=task["station"],
            task=task,
            decision=decision,
            outcome=outcome,
            reflection=reflection
        )
        
        # Reinforce/weaken used memories
        await reinforce_memories(
            decision.get("memory_references", []),
            outcome["outcome"]
        )
        
        # Update task status
        await complete_task(task_id, outcome)
        
        # Dream schedule
        if step_count % 3 == 0:
            await run_micro_dream(last_n=3)
        
        if step_count % 10 == 0:
            await run_dream()
            cycle = await increment_cycle()
        
        if step_count % 50 == 0:
            await run_deep_dream()


## Configuration

```python
# Environment variables
ANTHROPIC_API_KEY = ...          # Claude Sonnet for robot brain
OPENAI_API_KEY = ...             # Embeddings
DATABASE_URL = ...               # PostgreSQL connection

# Tuning
MICRO_DREAM_INTERVAL = 3        # steps between micro-dreams
DREAM_INTERVAL = 10             # steps between dreams
DEEP_DREAM_INTERVAL = 50        # steps between deep dreams
WORKING_MEMORY_RECENT = 5       # recent steps to load
WORKING_MEMORY_STATION = 5      # station memories to load
WORKING_MEMORY_SCARS = 3        # failure memories to load
CONFIDENCE_DECAY_REGULAR = 0.93 # per-cycle decay for normal memories
CONFIDENCE_DECAY_EMOTIONAL = 0.98  # per-cycle decay for failure/breakthrough
REINFORCE_BOOST = 1.15          # confidence multiplier on successful use
REINFORCE_PENALTY = 0.7         # confidence multiplier on failed use
PRUNE_THRESHOLD = 0.35          # below this → archive during dream
```

## Dual-mode operation

The robot can run in two modes for A/B testing:

### Dream mode ON (default)
Full dream architecture: micro-dream + dream + deep dream. Consolidation, healing, forgetting.

### Dream mode OFF (control group)
No dreaming. Episodic memories accumulate but are never consolidated. Working memory still loads recent steps + raw episodic (by station + recency). This is the baseline to compare against.

```bash
# Dream mode on
docker compose up robot

# Dream mode off (control)
DREAM_ENABLED=false docker compose up robot
```
