# Factory Simulation

## Overview

The factory is a simulated environment that generates tasks for the robot. It uses OpenAI o4-mini to create realistic, varied tasks and maintains dynamic state (equipment wear, incidents, shift patterns). The robot does NOT know the factory's internal rules — it has to learn them through experience.

## Stations

```
┌──────────────────────────────────────────────────────────────┐
│                    FACTORY FLOOR                              │
│                                                              │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  ASSEMBLY   │  │  QUALITY   │  │ PACKAGING  │            │
│  │  Tools:     │  │  Tools:    │  │  Tools:    │            │
│  │  wrench     │  │  scanner   │  │  label_pr  │            │
│  │  scanner    │  │  caliper   │  │  scale     │            │
│  │  press      │  │  camera    │  │  sealer    │            │
│  │  torque_ga  │  │  spec_sheet│  │  tape_gun  │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│                                                              │
│  ┌────────────┐  ┌────────────┐                             │
│  │MAINTENANCE │  │ INVENTORY  │                             │
│  │  Tools:     │  │  Tools:    │                             │
│  │  diagnostic│  │  scanner   │                             │
│  │  wrench    │  │  forklift  │                             │
│  │  multimeter│  │  tablet    │                             │
│  │  lubricant │  │  label_pr  │                             │
│  └────────────┘  └────────────┘                             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Station configuration

```python
STATIONS = {
    "assembly": {
        "tools": ["wrench", "scanner", "press", "torque_gauge"],
        "base_defect_rate": 0.20,
        "task_types": [
            "fasten", "mount", "align", "connect", "replace"
        ],
        "hidden_rules": {
            # Robot must LEARN these through experience
            "scanner_first": 0.3,     # +30% success if scanner used before action
            "torque_gauge": 0.2,      # +20% success if torque_gauge used
            "press_heavy": 0.25,      # +25% success if press used for heavy tasks
        }
    },
    "quality": {
        "tools": ["scanner", "caliper", "camera", "spec_sheet"],
        "base_defect_rate": 0.10,
        "task_types": [
            "inspect_batch", "verify_tolerance", "visual_check", "audit_records"
        ],
        "hidden_rules": {
            "spec_sheet_first": 0.25,  # +25% if spec_sheet consulted first
            "sample_size": 0.2,        # +20% if multiple tools used (larger sample)
            "camera_for_visual": 0.3,  # +30% if camera used for visual tasks
        }
    },
    "packaging": {
        "tools": ["label_printer", "scale", "sealer", "tape_gun"],
        "base_defect_rate": 0.15,
        "task_types": [
            "package_standard", "package_fragile", "label_batch", "seal_container"
        ],
        "hidden_rules": {
            "scale_verify": 0.25,      # +25% if scale used to verify weight
            "sealer_fragile": 0.3,     # +30% if sealer used for fragile items
            "label_first": 0.2,        # +20% if labeling done before sealing
        }
    },
    "maintenance": {
        "tools": ["diagnostic", "wrench", "multimeter", "lubricant"],
        "base_defect_rate": 0.25,
        "task_types": [
            "diagnose", "repair_mechanical", "repair_electrical", "preventive"
        ],
        "hidden_rules": {
            "diagnostic_first": 0.35,  # +35% if diagnostic used first
            "multimeter_electrical": 0.3, # +30% if multimeter for electrical tasks
            "lubricant_preventive": 0.25, # +25% if lubricant for preventive tasks
        }
    },
    "inventory": {
        "tools": ["scanner", "forklift", "tablet", "label_printer"],
        "base_defect_rate": 0.12,
        "task_types": [
            "count_stock", "receive_shipment", "organize_shelf", "update_records"
        ],
        "hidden_rules": {
            "tablet_records": 0.3,     # +30% if tablet used for record tasks
            "scanner_count": 0.25,     # +25% if scanner used for counting
            "forklift_heavy": 0.3,     # +30% if forklift for heavy items
        }
    }
}
```

## Factory state

The factory has dynamic state that changes over time, making tasks harder or easier unpredictably.

### Schema

```sql
CREATE TABLE factory_state (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station         TEXT NOT NULL,
    property        TEXT NOT NULL,
    value           FLOAT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(station, property)
);

-- Initial state per station
-- equipment_wear: 0.0 (new) to 1.0 (broken). Increases over time.
-- staffing_level: 0.5 to 1.0. Affects task difficulty.
-- incident_active: 0 or 1. Random events that increase difficulty.
-- shift: 1, 2, or 3. Different shifts have different error rates.
```

### State variables per station

| Variable | Range | Effect |
|----------|-------|--------|
| `equipment_wear` | 0.0 - 1.0 | Higher wear → harder tasks, more failures |
| `staffing_level` | 0.5 - 1.0 | Lower staffing → higher difficulty |
| `incident_active` | 0 or 1 | Active incident → +0.2 difficulty |
| `shift` | 1, 2, 3 | Shift 3 (night) → +0.1 difficulty |
| `tasks_since_maintenance` | 0 - 20 | More tasks without maintenance → equipment wears faster |

### State evolution (each cycle)

```python
def evolve_factory_state(state):
    for station in STATIONS:
        # Equipment wears with use
        state[station]["equipment_wear"] += random.uniform(0.01, 0.05)
        state[station]["equipment_wear"] = min(1.0, state[station]["equipment_wear"])
        
        # Random incidents (5% chance per cycle)
        if random.random() < 0.05:
            state[station]["incident_active"] = 1
        elif state[station]["incident_active"] and random.random() < 0.3:
            state[station]["incident_active"] = 0  # incident resolves
        
        # Shift rotation every 8 cycles
        state[station]["shift"] = (cycle // 8) % 3 + 1
        
        # Maintenance resets wear (if robot does maintenance tasks)
        state[station]["tasks_since_maintenance"] += 1
```

## Task generation (o4-mini)

The factory uses OpenAI o4-mini to generate realistic, varied tasks.

### Prompt

```
You are a factory task generator. Generate ONE task for the {station} station.

Station tools available: {tools}
Task types: {task_types}

Current conditions:
- Equipment wear: {wear}% (higher = more likely to have issues)
- Shift: {shift} (night shift = more fatigue-related issues)
- Incident active: {incident} (if yes, describe related complication)
- Tasks since last maintenance: {count}

Generate a realistic factory task. Be specific about what component, what issue, what needs to be done.
Vary the difficulty based on conditions.

Return JSON:
{
  "task": "specific description of what needs to be done",
  "station": "{station}",
  "difficulty": 0.0-1.0,
  "context": "any relevant environmental context",
  "optimal_tools": ["the best tools for this specific task"],
  "category": "one of: {task_types}"
}
```

### Example generated tasks

**Assembly, normal conditions:**
```json
{
  "task": "Mount pressure relief valve onto manifold block B-7. Valve must be aligned within 0.5mm tolerance before torquing to 45Nm.",
  "station": "assembly",
  "difficulty": 0.5,
  "context": "Standard daytime operation. Equipment in good condition.",
  "optimal_tools": ["scanner", "wrench", "torque_gauge"],
  "category": "mount"
}
```

**Maintenance, high wear + incident:**
```json
{
  "task": "Conveyor belt on line 3 stuttering intermittently. Operators report unusual vibration and occasional error code E-47 on the PLC display. Last maintenance was 18 tasks ago.",
  "station": "maintenance",
  "difficulty": 0.85,
  "context": "Night shift. Equipment wear at 78%. Active incident: power fluctuations in sector B.",
  "optimal_tools": ["diagnostic", "multimeter"],
  "category": "diagnose"
}
```

## Outcome evaluation (deterministic + random)

The factory evaluates the robot's work. This is NOT an LLM call — it's deterministic logic with randomness.

```python
def evaluate_outcome(station: str, task: dict, tools_used: list[str], factory_state: dict) -> dict:
    """Evaluate the robot's work. Returns outcome + detail."""
    config = STATIONS[station]
    
    # Base score
    score = 0.5
    
    # Apply hidden rules (robot doesn't know these)
    for rule_name, bonus in config["hidden_rules"].items():
        if check_rule(rule_name, tools_used, task):
            score += bonus
    
    # Penalty for wrong tools
    optimal = set(task["optimal_tools"])
    used = set(tools_used)
    missing_critical = optimal - used
    score -= len(missing_critical) * 0.15
    
    # Factory state modifiers
    state = factory_state[station]
    score -= state["equipment_wear"] * 0.2        # worn equipment hurts
    score -= (1 - state["staffing_level"]) * 0.1  # low staffing hurts
    if state["incident_active"]:
        score -= 0.15                              # active incident hurts
    if state["shift"] == 3:
        score -= 0.08                              # night shift penalty
    
    # Difficulty modifier
    score -= task["difficulty"] * 0.3
    
    # Random noise (real world is noisy)
    score += random.uniform(-0.15, 0.15)
    
    # Determine outcome
    if score >= 0.6:
        outcome = "success"
    elif score >= 0.3:
        outcome = "partial"
    else:
        outcome = "failure"
    
    return {
        "outcome": outcome,
        "score": round(max(0, min(1, score)), 2),
        "detail": generate_outcome_detail(outcome, station, task, tools_used)
    }


def generate_outcome_detail(outcome, station, task, tools_used):
    """Generate a human-readable outcome description."""
    # This could be another o4-mini call for realism,
    # or simple template-based for cost savings
    ...
```

## Task queue schema

```sql
CREATE TABLE tasks (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station     TEXT NOT NULL,
    task        TEXT NOT NULL,
    difficulty  FLOAT NOT NULL,
    context     TEXT,
    optimal_tools TEXT[] NOT NULL,
    category    TEXT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending', 'in_progress', 'completed', 'failed')),
    outcome     TEXT CHECK (outcome IN ('success', 'partial', 'failure')),
    outcome_detail TEXT,
    score       FLOAT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    started_at  TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    cycle       INTEGER,
    step        INTEGER
);

CREATE INDEX idx_tasks_status ON tasks(status);
```

## Factory run loop

```python
async def factory_loop(interval_seconds=30):
    """Generate tasks on an interval."""
    while True:
        # Pick a random station (weighted by need)
        station = pick_station()
        
        # Get current factory state
        state = get_factory_state(station)
        
        # Generate task via o4-mini
        task = await generate_task(station, state)
        
        # Insert into queue
        insert_task(task)
        
        # Notify robot
        notify("new_task", task["id"])
        
        # Evolve factory state
        evolve_factory_state()
        
        await asyncio.sleep(interval_seconds)
```
