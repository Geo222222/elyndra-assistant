# Phase Next Milestone: Enhanced Autonomy & Context Management

## Overview

This milestone implements enhanced autonomy features, fitness-based plan selection, context budget management, and comprehensive self-check validation.

## Features Implemented

### 1. `/selfcheck/run` Aggregator ✅

**Location**: `backend/services/selfcheck.py`

**Functionality**:
- Runs three stages sequentially:
  1. **Selftest**: End-to-end validation with test scenarios
  2. **Benchmark**: Repository benchmark on preset repos
  3. **Follow-Through Validation**: E2E validation test suite
- Generates dated evidence bundle in `.agent/evidence/follow_through_{timestamp}/`
- Creates `SELF_CHECK_SUMMARY.md` with pass/fail status for each stage
- Overall pass requires ALL stages to pass (selftest AND benchmark AND follow-through)

**Evidence Bundle**:
- `SELF_CHECK_SUMMARY.md`: Summary of all stages
- `SUMMARY.md`: Follow-through test results
- `WS_EVENT_LOG.jsonl`: WebSocket event log with timestamps
- `HTTP_TRACE.jsonl`: HTTP request/response trace
- `TIMING_HISTOGRAMS.md`: Timing statistics

**Acceptance Criteria**:
- ✅ `/selfcheck/run` returns check ID immediately
- ✅ All three stages execute sequentially
- ✅ Evidence bundle created with timestamped directory
- ✅ `SELF_CHECK_SUMMARY.md` generated with all stage results
- ✅ Overall pass only if all stages pass

### 2. Fitness Service ✅

**Location**: `backend/services/fitness.py`

**Functionality**:
- **Hard Gates** (fitness=0.0):
  - `files_touched > max_files_touched`
  - `security_flags > 0`
  - `tests_total > 0` and `tests_passed == 0`
- **Weighted Score** for passing candidates:
  - `tests`: Test pass rate (weight: 0.5)
  - `bench`: Benchmark score (weight: 0.2)
  - `conf`: Confidence score (weight: 0.2)
  - `files`: Inverse normalized file count (weight: 0.05)
  - `sec`: Security score (weight: 0.05)

**Usage**:
```python
from backend.services.fitness import calculate_fitness, FitnessWeights

fitness = calculate_fitness(
    tests_passed=10,
    tests_total=12,
    bench_score=0.85,
    confidence=0.8,
    files_touched=3,
    max_files=10,
    security_flags=0,
    max_files_touched=10,
    weights=FitnessWeights(tests=0.5, bench=0.2, conf=0.2, files=0.05, sec=0.05),
)
```

**Acceptance Criteria**:
- ✅ Hard gates return 0.0 fitness
- ✅ Weighted score calculated correctly
- ✅ Fitness clamped to [0.0, 1.0]
- ✅ Configurable weights via `FitnessWeights`

### 3. Champion-Challenger Service ✅

**Location**: `backend/services/champion_challenger.py`

**Functionality**:
- **UCB1 Selection**: Upper Confidence Bound algorithm for variant selection
- **Variant Tracking**: Tracks plays, rewards, mean reward, confidence intervals
- **Experiment Management**: Creates experiments with champion and challengers
- **Promotion Scaffold**: `should_promote_challenger()` method (not yet implemented)
- **Canary Evaluation**: Records results for variant evaluation

**Usage**:
```python
from backend.services.champion_challenger import get_champion_challenger_manager

manager = get_champion_challenger_manager()
experiment = manager.create_experiment("exp_1", "champ_1", "Champion")
challenger = manager.add_challenger("exp_1", "chall_1", "Challenger")
variant = experiment.select_variant()  # UCB1 selection
experiment.record_result(variant.id, 0.85)  # Record fitness score
```

**Acceptance Criteria**:
- ✅ UCB1 selection prioritizes unexplored variants
- ✅ Variant tracking records plays and rewards
- ✅ Mean reward and confidence intervals calculated correctly
- ✅ Promotion scaffold exists (no implementation yet)

### 4. Dashboard Autonomy Toggle ✅

**Location**: `frontend-react/src/components/panels/DashboardPanel.tsx`

**Functionality**:
- **Autonomy Toggle**: Checkbox to enable EA mode + DAG execution
- **Parameters**:
  - `K`: Number of candidate plans (1-10, default: 4)
  - `Max Files`: Maximum files to change (1-50, default: 10)
  - `Max Hunks`: Maximum diff hunks (1-200, default: 50)
  - `Min Confidence`: Minimum confidence score (0-1, default: 0.7)
- **DAG Timeline**: Renders tool-event timeline showing node execution status
- **Auto-Task Integration**: Calls `/autotask/run` with parameters, polls `/autotask/dag` for timeline

**UI Components**:
- Grid layout for parameters (2x2)
- Real-time DAG timeline with node status badges
- Status colors: green (completed), blue (running), red (failed), gray (pending)

**Acceptance Criteria**:
- ✅ Autonomy toggle enables/disables parameter inputs
- ✅ Parameters passed to `/autotask/run` endpoint
- ✅ DAG timeline fetched and displayed after execution starts
- ✅ Timeline updates every 2 seconds during execution
- ✅ Node status badges show correct colors

### 5. Planner EA Mode Enhancement ✅

**Location**: `backend/services/planner.py`

**Functionality**:
- **EA Mode**: Generates K candidate plans with prompt variants
- **Fitness Evaluation**: Uses `fitness.py` service to evaluate candidates
- **Best Selection**: Selects plan with highest fitness score
- **Memory Persistence**: Stores candidate metadata in `vector_longterm` memory
- **Context Support**: Accepts `context_snippets` and `context_budget` parameters

**Prompt Variants**:
- `surgical`: Minimal changes
- `comprehensive`: All related files
- `minimal`: Smallest possible change
- `iterative`: Incremental steps

**Fitness Calculation**:
- Uses `calculate_fitness()` with configurable weights
- At plan stage: only `confidence` and `files_touched` available
- At EA engine stage: full fitness with tests, benchmarks, security

**Acceptance Criteria**:
- ✅ EA mode generates K candidate plans
- ✅ Fitness calculated for each candidate
- ✅ Best plan selected by fitness
- ✅ Candidate metadata stored in `vector_longterm` memory
- ✅ Context snippets included in prompts (trimmed to budget if specified)

### 6. Plans Panel Context Budget UI ✅

**Location**: `frontend-react/src/components/panels/PlansPanel.tsx`

**Functionality**:
- **Context Budget Input**: Token budget field (optional, 0-100000)
- **Token Estimation**: Real-time calculation of estimated tokens (4 chars per token)
- **Progress Bar**: Visual indicator of budget usage
  - Green: < 90% of budget
  - Yellow: 90-100% of budget
  - Red: > 100% of budget (will be truncated)
- **Context Snippets Display**: Shows list of added snippets with path and line ranges
- **Clear Button**: Removes all context snippets

**Integration**:
- `context_snippets[]` passed to `/ide/plan` endpoint
- `context_budget` passed to `/ide/plan` endpoint
- Backend trims snippets to fit budget if exceeded

**Acceptance Criteria**:
- ✅ Context budget input accepts numeric values
- ✅ Token estimation updates in real-time
- ✅ Progress bar shows correct color based on usage
- ✅ Context snippets displayed with path and line ranges
- ✅ Parameters passed to `/ide/plan` endpoint

### 7. DAG Timeline Endpoint ✅

**Location**: `backend/api/routes_autotask.py`

**Functionality**:
- **Endpoint**: `GET /autotask/dag?execution_id={id}`
- **Returns**: Timeline with nodes and their execution status
- **Timeline Structure**:
  ```json
  {
    "execution_id": "abc123",
    "goal": "Add error handling",
    "project_root": "/path/to/project",
    "timeline": [
      {
        "node_id": "plan",
        "type": "plan",
        "status": "completed",
        "started_at": "2025-01-01T12:00:00Z",
        "completed_at": "2025-01-01T12:00:05Z",
        "error": null,
        "result": {...}
      }
    ],
    "created_at": "2025-01-01T12:00:00Z",
    "updated_at": "2025-01-01T12:00:05Z"
  }
  ```

**Acceptance Criteria**:
- ✅ Endpoint returns timeline for execution ID
- ✅ Timeline includes all nodes with status and timestamps
- ✅ Nodes sorted by start time
- ✅ Returns 404 if execution not found

## API Changes

### Backend

#### `/selfcheck/run` (POST)
- **Enhanced**: Now includes follow-through validation stage
- **Response**: Includes `stages.follow_through` with metrics and evidence path

#### `/ide/plan` (POST)
- **New Parameters**:
  - `context_snippets`: Array of code snippets with path, content, start_line, end_line
  - `context_budget`: Optional token budget (trims snippets if exceeded)
- **Response**: Plan with context snippets included in planning prompt

#### `/autotask/dag` (GET) - NEW
- **Query Parameters**: `execution_id`
- **Response**: DAG execution timeline with node status and timestamps

### Frontend

#### `api.plans.create()`
- **New Parameters**:
  - `context_snippets`: Optional array of snippets
  - `context_budget`: Optional token budget

#### `api.autotask.dag()` - NEW
- **Parameters**: `executionId`
- **Returns**: Timeline with nodes and execution status

## Acceptance Tests

### Test 1: Self-Check Aggregator
```bash
# Start backend
python startback.py

# Run self-check
curl -X POST http://localhost:8787/selfcheck/run

# Check status
curl http://localhost:8787/selfcheck/status?id={check_id}

# Verify evidence bundle exists
ls -la .agent/evidence/follow_through_*/
cat .agent/evidence/follow_through_*/SELF_CHECK_SUMMARY.md
```

**Expected**:
- ✅ Check ID returned immediately
- ✅ All three stages complete
- ✅ Evidence bundle created with timestamp
- ✅ `SELF_CHECK_SUMMARY.md` shows pass/fail for each stage

### Test 2: Fitness Service
```python
from backend.services.fitness import calculate_fitness, FitnessWeights

# Test hard gate: files exceeded
fitness = calculate_fitness(files_touched=15, max_files_touched=10)
assert fitness == 0.0

# Test hard gate: security flags
fitness = calculate_fitness(security_flags=1)
assert fitness == 0.0

# Test weighted score
fitness = calculate_fitness(
    tests_passed=10, tests_total=12,
    bench_score=0.85,
    confidence=0.8,
    files_touched=3, max_files=10,
)
assert 0.0 <= fitness <= 1.0
```

**Expected**:
- ✅ Hard gates return 0.0
- ✅ Weighted score calculated correctly
- ✅ Fitness in [0.0, 1.0] range

### Test 3: Champion-Challenger
```python
from backend.services.champion_challenger import get_champion_challenger_manager

manager = get_champion_challenger_manager()
exp = manager.create_experiment("test", "champ", "Champion")
chall = manager.add_challenger("test", "chall", "Challenger")

# First selection should prioritize unexplored challenger
variant1 = exp.select_variant()
assert variant1.id == "chall"  # UCB1 should select unexplored

# Record result
exp.record_result("chall", 0.9)

# Second selection should consider both
variant2 = exp.select_variant()
assert variant2.id in ["champ", "chall"]
```

**Expected**:
- ✅ UCB1 selects unexplored variants first
- ✅ Results recorded correctly
- ✅ Mean reward and confidence intervals updated

### Test 4: Dashboard Autonomy Toggle
1. Open Dashboard panel
2. Enable "Autonomy Mode" toggle
3. Set parameters: K=4, Max Files=10, Max Hunks=50, Min Confidence=0.7
4. Enter goal and project root
5. Click "Start Auto-Task"
6. Verify DAG timeline appears and updates

**Expected**:
- ✅ Toggle enables/disables parameter inputs
- ✅ Parameters passed to backend
- ✅ DAG timeline appears after execution starts
- ✅ Timeline updates every 2 seconds
- ✅ Node status badges show correct colors

### Test 5: Planner EA Mode
```python
from backend.services.planner import generate_plan

plan = await generate_plan(
    goal="Add error handling",
    project_root="/path/to/project",
    constraints={},
    ea_mode=True,
    ea_k=4,
    context_snippets=[
        {"path": "src/main.py", "content": "...", "start_line": 10, "end_line": 20}
    ],
    context_budget=1000,
)
```

**Expected**:
- ✅ K candidate plans generated
- ✅ Fitness calculated for each
- ✅ Best plan selected
- ✅ Context snippets included in prompts
- ✅ Snippets trimmed to budget if exceeded

### Test 6: Plans Panel Context Budget
1. Open Plans panel
2. Enter goal and project root
3. Set context budget to 1000 tokens
4. Add context snippets (if supported in UI)
5. Verify token estimation and progress bar
6. Create plan

**Expected**:
- ✅ Context budget input accepts values
- ✅ Token estimation updates in real-time
- ✅ Progress bar shows correct color
- ✅ Parameters passed to `/ide/plan` endpoint

### Test 7: DAG Timeline Endpoint
```bash
# Start auto-task
curl -X POST http://localhost:8787/autotask/run \
  -H "Content-Type: application/json" \
  -d '{"goal": "Add error handling", "project_root": "/path/to/project", "ea_mode": true, "ea_k": 4}'

# Get timeline
curl http://localhost:8787/autotask/dag?execution_id={execution_id}
```

**Expected**:
- ✅ Timeline returned with all nodes
- ✅ Nodes sorted by start time
- ✅ Status and timestamps included

## Constraints

- **Backend Contracts**: All changes maintain existing API contracts
- **Structure**: No structural refactoring (minimal diff size)
- **Writes**: All writes go through existing endpoints and patterns
- **Worktrees**: Writes restricted to worktrees only
- **Degraded Mode**: `degraded:true` banners surfaced on retries

## Files Created

1. `backend/services/fitness.py` - Fitness calculation service
2. `backend/services/champion_challenger.py` - UCB1 selection scaffold
3. `PHASE_NEXT_MILESTONE.md` - This document

## Files Modified

1. `backend/services/selfcheck.py` - Added follow-through validation stage
2. `backend/services/planner.py` - EA mode uses fitness service, supports context snippets
3. `backend/api/routes_autotask.py` - Added DAG timeline endpoint
4. `backend/api/routes_ide.py` - Accepts context_snippets and context_budget
5. `backend/agent/schemas/plan.py` - Added context_snippets and context_budget fields
6. `frontend-react/src/components/panels/DashboardPanel.tsx` - Added Autonomy toggle and DAG timeline
7. `frontend-react/src/components/panels/PlansPanel.tsx` - Added Context Budget UI
8. `frontend-react/src/lib/api.ts` - Added autotask.dag() and updated plans.create()
9. `frontend-react/src/store/index.ts` - Updated createPlan() and startAutoTask() signatures
10. `test_e2e_validation.py` - Support for EVIDENCE_DIR environment variable

## Acceptance Checklist

- [x] `/selfcheck/run` aggregates selftest + benchmark + follow-through
- [x] Evidence bundle created with dated directory
- [x] `SELF_CHECK_SUMMARY.md` generated
- [x] `fitness.py` implements hard gates and weighted score
- [x] `champion_challenger.py` implements UCB1 scaffold
- [x] Dashboard Autonomy toggle with K/max_files/max_hunks/min_conf inputs
- [x] DAG timeline endpoint returns node execution timeline
- [x] Planner EA mode uses fitness service
- [x] Planner persists candidate metadata in `vector_longterm` memory
- [x] Plans Panel Context Budget UI with token estimation and progress bar
- [x] `/ide/plan` accepts `context_snippets[]` and `context_budget`
- [x] Backend trims context snippets to budget if exceeded
- [x] All writes restricted to worktrees
- [x] Degraded mode banners surfaced on retries

## Next Steps

1. Implement champion promotion logic in `champion_challenger.py`
2. Add UI for adding context snippets in Plans Panel
3. Enhance DAG timeline with detailed node results
4. Add fitness visualization in Dashboard
5. Implement context snippet selection from code graph

