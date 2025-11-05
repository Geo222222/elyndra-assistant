# EA API JSON Contract

## Overview

This document defines the JSON contract for EA (Evolutionary Algorithm) API endpoints and WebSocket events, and compares it with the frontend implementation to identify mismatches.

---

## 1. REST API Endpoints

### 1.1. POST `/ea/start`

**Request**:
```json
{
  "goal": string,
  "project_root": string,
  "pop_size"?: number,           // 4-50, optional
  "generations"?: number,          // 2-20, optional
  "mutation_rate"?: number,        // 0.0-1.0, optional
  "crossover_rate"?: number,      // 0.0-1.0, optional
  "elitism"?: number,             // 0-10, optional
  "max_concurrency"?: number,      // 1-16, optional
  "weights"?: {
    "tests": number,               // 0.0-1.0
    "bench": number,               // 0.0-1.0
    "conf": number,                // 0.0-1.0
    "files": number,               // 0.0-1.0
    "sec": number                  // 0.0-1.0
  },
  "max_files_touched"?: number,   // 1-20, optional
  "enable_bench"?: boolean,       // optional
  "seed"?: number                 // optional
}
```

**Response**:
```json
{
  "run_id": string,
  "status": "started",
  "config": {
    "goal": string,
    "project_root": string,
    "pop_size": number,
    "generations": number,
    "mutation_rate": number,
    "crossover_rate": number,
    "elitism": number,
    "max_concurrency": number,
    "weights": {
      "tests": number,
      "bench": number,
      "conf": number,
      "files": number,
      "sec": number
    },
    "max_files_touched": number,
    "enable_bench": boolean,
    "seed": number | null
  },
  "source": "system",
  "degraded": false
}
```

**Error Response**:
```json
{
  "degraded": true,
  "source": "system",
  "error": string
}
```

---

### 1.2. GET `/ea/status?run_id={run_id}`

**Request**:
- Query parameter: `run_id: string`

**Response**:
```json
{
  "run_id": string,
  "status": "running" | "stopped" | "complete" | "failed",
  "generation": number,
  "best_fitness": number | null,
  "best_candidate_id": string | null,
  "config": {
    "goal": string,
    "project_root": string,
    "pop_size": number,
    "generations": number,
    "mutation_rate": number,
    "crossover_rate": number,
    "elitism": number,
    "max_concurrency": number,
    "weights": {
      "tests": number,
      "bench": number,
      "conf": number,
      "files": number,
      "sec": number
    },
    "max_files_touched": number,
    "enable_bench": boolean,
    "seed": number | null
  },
  "candidates": [
    {
      "id": string,
      "run_id": string,
      "generation": number,
      "chromosome": {
        "planner_style": "surgical" | "broad" | "refactor",
        "n_files_cap": number,
        "test_focus": "unit" | "integration" | "e2e" | "auto",
        "diff_granularity": "line" | "hunk" | "file",
        "reasoning_depth": 1 | 2
      },
      "metrics": {
        "tests_passed": number,
        "tests_failed": number,
        "tests_total": number,
        "bench_delta": number,
        "confidence": number,
        "files_touched": number,
        "security_flags": number
      },
      "fitness": number,
      "artifacts": {
        "plan_id": string | null,
        "worktree_path": string | null,
        "diff_path": string | null,
        "log_path": string | null,
        "error": string | null
      },
      "created_at": string | null  // ISO 8601 format
    }
  ],
  "source": "system",
  "degraded": false
}
```

**Error Response (404)**:
```json
{
  "error": "Run not found",
  "run_id": string
}
```

**Error Response (500)**:
```json
{
  "degraded": true,
  "source": "system",
  "error": string
}
```

---

### 1.3. POST `/ea/stop`

**Request**:
```json
{
  "run_id": string
}
```

**Response**:
```json
{
  "run_id": string,
  "status": "stopped",
  "message": "EA run stopped" | "EA run marked as stopped",
  "source": "system",
  "degraded": false
}
```

**Error Response (400)**:
```json
{
  "error": "run_id required"
}
```

**Error Response (404)**:
```json
{
  "error": "Run not found",
  "run_id": string
}
```

**Error Response (500)**:
```json
{
  "degraded": true,
  "source": "system",
  "error": string
}
```

---

## 2. WebSocket Events

### 2.1. `ea.progress`

**Event Type**: `"ea.progress"`

**Payload Variants**:

**Variant 1: Initialization** (emitted at start):
```json
{
  "run_id": string,
  "generation": 0,
  "stage": "init",
  "message": "Initializing EA run",
  "source": "system"
}
```

**Variant 2: Generation Start** (emitted at start of each generation):
```json
{
  "run_id": string,
  "generation": number,
  "stage": "evaluate",
  "message": "Evaluating generation {N}",
  "source": "system"
}
```

**Variant 3: Generation Complete** (emitted after each generation completes):
```json
{
  "run_id": string,
  "generation": number,
  "best_fitness": number,
  "mean_fitness": number,
  "message": "Generation {N} complete",
  "source": "system"
}
```

**Note**: Fitness metrics (`best_fitness`, `mean_fitness`) are only included in the "Generation Complete" variant. The frontend should check for their presence before using them.

---

### 2.2. `ea.candidate`

**Event Type**: `"ea.candidate"`

**Payload**:
```json
{
  "run_id": string,
  "id": string,                    // Candidate ID
  "generation": number,
  "fitness": number,
  "tests_passed": number,
  "tests_failed": number,
  "files_touched": number,
  "confidence": number,
  "security_flags": number,
  "bench_delta": number,
  "source": "system"
}
```

**Note**: This event does NOT include `chromosome` data in the payload. Chromosome data is only available via `/ea/status`.

---

### 2.3. `ea.done`

**Event Type**: `"ea.done"`

**Payload Variants**:

**Variant 1: Complete** (emitted on successful completion):
```json
{
  "run_id": string,
  "status": "complete",
  "best_fitness": number,
  "source": "system"
}
```

**Variant 2: Failed** (emitted on failure):
```json
{
  "run_id": string,
  "status": "failed",
  "error": string,
  "source": "system"
}
```

**Note**: This event does NOT include `generation` or `best_candidate_id`. These must be fetched from `/ea/status` after receiving the event.

---

## 3. Frontend Implementation Comparison

### 3.1. POST `/ea/start`

**Frontend Contract** (`frontend-react/src/lib/api.ts`, lines 414-443):
```typescript
start: (request: {
  goal: string;
  project_root: string;
  pop_size?: number;
  generations?: number;
  mutation_rate?: number;
  crossover_rate?: number;
  elitism?: number;
  max_concurrency?: number;
  weights?: {
    tests: number;
    bench: number;
    conf: number;
    files: number;
    sec: number;
  };
  max_files_touched?: number;
  enable_bench?: boolean;
  seed?: number;
}) => Promise<{
  run_id: string;
  status: string;
  config: any;
  source: string;
  degraded: boolean;
}>
```

**Status**: ✅ **MATCH** - Request and response types match backend contract.

---

### 3.2. GET `/ea/status`

**Frontend Contract** (`frontend-react/src/lib/api.ts`, lines 444-455):
```typescript
status: (run_id: string) => Promise<{
  run_id: string;
  status: string;
  generation: number;
  best_fitness: number | null;
  best_candidate_id: string | null;
  config: any;
  candidates: any[];
  source: string;
  degraded: boolean;
}>
```

**Frontend Type Definition** (`frontend-react/src/components/panels/EAPanel.tsx`, lines 7-36):
```typescript
interface EACandidate {
  id: string;
  generation: number;
  fitness: number;
  metrics: {
    tests_passed: number;
    tests_failed: number;
    tests_total: number;
    bench_delta: number;
    confidence: number;
    files_touched: number;
    security_flags: number;
  };
  chromosome: {
    planner_style: string;
    n_files_cap: number;
    test_focus: string;
    diff_granularity: string;
    reasoning_depth: number;
  };
}

interface EARunStatus {
  run_id: string;
  status: string;
  generation: number;
  best_fitness: number | null;
  best_candidate_id: string | null;
  candidates: EACandidate[];
}
```

**Mismatches**:

1. ❌ **Missing `artifacts` field**: Frontend `EACandidate` interface does not include `artifacts` field, but backend returns it.
2. ❌ **Missing `created_at` field**: Frontend `EACandidate` interface does not include `created_at` field, but backend returns it.
3. ❌ **Missing `run_id` in candidate**: Backend includes `run_id` in each candidate, but frontend interface doesn't.
4. ⚠️ **`tests_total` computed**: Frontend computes `tests_total` from `tests_passed + tests_failed`, but backend returns it directly in `metrics.tests_total`.

---

### 3.3. POST `/ea/stop`

**Frontend Contract** (`frontend-react/src/lib/api.ts`, lines 456-466):
```typescript
stop: (run_id: string) => Promise<{
  run_id: string;
  status: string;
  message: string;
  source: string;
  degraded: boolean;
}>
```

**Status**: ✅ **MATCH** - Request and response types match backend contract.

---

### 3.4. WebSocket Event: `ea.progress`

**Frontend Handler** (`frontend-react/src/components/panels/EAPanel.tsx`, lines 80-116):
```typescript
case 'ea.progress':
  const gen = data.generation ?? data.gen ?? 0;
  setCurrentGeneration(gen);
  if (data.best_fitness !== undefined) {
    setBestFitness(data.best_fitness);
    // ...
  }
  if (data.mean_fitness !== undefined) {
    setMeanFitness(data.mean_fitness);
    // ...
  }
```

**Mismatches**:

1. ✅ **Conditional `best_fitness` and `mean_fitness`**: Backend DOES include these in "Generation Complete" progress events, and frontend correctly checks for their presence. **This is correct**.
2. ⚠️ **Fallback `data.gen`**: Frontend uses `data.gen ?? 0` as fallback, but backend only sends `generation`. **Remove fallback**.

**Backend Payload Variants** (from `backend/agent/ea/engine.py`):

1. **Init** (line 58-65):
```python
{
    "run_id": self.run_id,
    "generation": 0,
    "stage": "init",
    "message": "Initializing EA run",
    "source": "system"
}
```

2. **Generation Start** (line 77-85):
```python
{
    "run_id": self.run_id,
    "generation": gen,
    "stage": "evaluate",
    "message": f"Evaluating generation {gen + 1}",
    "source": "system"
}
```

3. **Generation Complete** (line 123-132):
```python
{
    "run_id": self.run_id,
    "generation": gen,
    "best_fitness": best.fitness if best else 0.0,
    "mean_fitness": mean,
    "message": f"Generation {gen + 1} complete",
    "source": "system"
}
```

---

### 3.5. WebSocket Event: `ea.candidate`

**Frontend Handler** (`frontend-react/src/components/panels/EAPanel.tsx`, lines 119-147):
```typescript
case 'ea.candidate':
  const candidateId = data.id || data.candidate_id || `candidate-${Date.now()}`;
  const gen = data.generation ?? data.gen ?? 0;
  const newCandidate: EACandidate = {
    id: candidateId,
    generation: gen,
    fitness: data.fitness || 0,
    metrics: {
      tests_passed: data.tests_passed || 0,
      tests_failed: data.tests_failed || 0,
      tests_total: (data.tests_passed || 0) + (data.tests_failed || 0),
      bench_delta: data.bench_delta || data.bench_improvement || 0,
      confidence: data.confidence || 0,
      files_touched: data.files_touched || 0,
      security_flags: data.security_flags || 0,
    },
    chromosome: {
      planner_style: data.chromosome?.planner_style || data.planner_style || 'surgical',
      n_files_cap: data.chromosome?.n_files_cap || data.n_files_cap || 4,
      test_focus: data.chromosome?.test_focus || 'auto',
      diff_granularity: data.chromosome?.diff_granularity || 'hunk',
      reasoning_depth: data.chromosome?.reasoning_depth || 1,
    },
  };
```

**Mismatches**:

1. ❌ **Missing chromosome data**: Backend `ea.candidate` event does NOT include `chromosome` data, but frontend tries to extract it.
2. ⚠️ **Fallback `data.candidate_id`**: Frontend uses `data.candidate_id` as fallback, but backend only sends `id`.
3. ⚠️ **Fallback `data.gen`**: Frontend uses `data.gen ?? 0` as fallback, but backend only sends `generation`.
4. ⚠️ **Fallback `data.bench_improvement`**: Frontend uses `data.bench_improvement` as fallback, but backend only sends `bench_delta`.
5. ⚠️ **Chromosome extraction attempts**: Frontend tries to extract chromosome from both `data.chromosome` and `data.planner_style`, but backend doesn't send chromosome data in the event.

**Backend Payload** (from `backend/agent/ea/engine.py`, lines 337-351):
```python
{
    "run_id": self.run_id,
    "id": candidate_id,
    "generation": generation,
    "fitness": candidate.fitness,
    "tests_passed": candidate.tests_passed,
    "tests_failed": candidate.tests_failed,
    "files_touched": candidate.files_touched,
    "confidence": candidate.confidence,
    "security_flags": candidate.security_flags,
    "bench_delta": candidate.bench_delta,
    "source": "system"
}
```

---

### 3.6. WebSocket Event: `ea.done`

**Frontend Handler** (`frontend-react/src/components/panels/EAPanel.tsx`, lines 149-162):
```typescript
case 'ea.done':
  setIsRunning(false);
  if (runId) {
    getEAStatus(runId)
      .then((fullStatus) => {
        setStatus(fullStatus);
        if (fullStatus.candidates) {
          setCandidates(fullStatus.candidates);
        }
      })
      .catch(console.error);
  }
  showNotification('success', `EA run completed. Best fitness: ${(data.best_fitness || 0).toFixed(3)}`);
  break;
```

**Status**: ✅ **MATCH** - Frontend correctly uses `data.best_fitness` and fetches full status via API.

---

## 4. Summary of Mismatches

### Critical Mismatches

1. ⚠️ **`ea.progress` event conditional fields**:
   - Frontend correctly checks for `best_fitness` and `mean_fitness` presence.
   - Backend includes these only in "Generation Complete" events.
   - **Status**: ✅ Correct behavior, but should document the conditional nature.

2. ❌ **`ea.candidate` event missing chromosome data**:
   - Frontend tries to extract chromosome from event, but backend doesn't send it.
   - **Fix**: Remove chromosome extraction from event handler, fetch from `/ea/status` instead.

3. ❌ **`EACandidate` interface missing `artifacts` field**:
   - Backend returns `artifacts` in candidates, but frontend doesn't handle it.
   - **Fix**: Add `artifacts` field to `EACandidate` interface.

4. ❌ **`EACandidate` interface missing `created_at` field**:
   - Backend returns `created_at` in candidates, but frontend doesn't handle it.
   - **Fix**: Add `created_at` field to `EACandidate` interface.

### Minor Mismatches

5. ⚠️ **Frontend uses fallback `data.gen`**:
   - Backend sends `generation`, not `gen`.
   - **Fix**: Remove `data.gen` fallback.

6. ⚠️ **Frontend uses fallback `data.candidate_id`**:
   - Backend sends `id`, not `candidate_id`.
   - **Fix**: Remove `data.candidate_id` fallback.

7. ⚠️ **Frontend uses fallback `data.bench_improvement`**:
   - Backend sends `bench_delta`, not `bench_improvement`.
   - **Fix**: Remove `data.bench_improvement` fallback.

---

## 5. Code Diffs to Fix Frontend

### Fix 1: Update `EACandidate` Interface

**File**: `frontend-react/src/components/panels/EAPanel.tsx`

```diff
interface EACandidate {
  id: string;
+ run_id?: string;
  generation: number;
  fitness: number;
  metrics: {
    tests_passed: number;
    tests_failed: number;
    tests_total: number;
    bench_delta: number;
    confidence: number;
    files_touched: number;
    security_flags: number;
  };
  chromosome: {
    planner_style: string;
    n_files_cap: number;
    test_focus: string;
    diff_granularity: string;
    reasoning_depth: number;
  };
+ artifacts?: {
+   plan_id?: string | null;
+   worktree_path?: string | null;
+   diff_path?: string | null;
+   log_path?: string | null;
+   error?: string | null;
+  };
+ created_at?: string | null;
}
```

---

### Fix 2: Fix `ea.progress` Event Handler

**File**: `frontend-react/src/components/panels/EAPanel.tsx`

```diff
        case 'ea.progress':
-          const gen = data.generation ?? data.gen ?? 0;
+          const gen = data.generation ?? 0;
          setCurrentGeneration(gen);
+          // Note: best_fitness and mean_fitness are only included in "Generation Complete" events
+          // They are also available via /ea/status for consistency
          if (data.best_fitness !== undefined) {
            setBestFitness(data.best_fitness);
            // Only append if it's a new generation (avoid duplicates)
            setBestFitnessHistory((prev) => {
              if (prev.length === 0 || prev[prev.length - 1] !== data.best_fitness) {
                return [...prev, data.best_fitness];
              }
              return prev;
            });
          }
          if (data.mean_fitness !== undefined) {
            setMeanFitness(data.mean_fitness);
            // Only append if it's a new generation (avoid duplicates)
            setMeanFitnessHistory((prev) => {
              if (prev.length === 0 || prev[prev.length - 1] !== data.mean_fitness) {
                return [...prev, data.mean_fitness];
              }
              return prev;
            });
          }
          // Refresh status periodically to get full candidate list
          if (runId && isRunning) {
            getEAStatus(runId)
              .then((statusData) => {
                setStatus(statusData);
                if (statusData.candidates) {
                  setCandidates(statusData.candidates);
                  statusData.candidates.forEach((c: EACandidate) => {
                    candidatesMapRef.current.set(c.id, c);
                  });
                }
              })
              .catch(console.error);
          }
          break;
```

---

### Fix 3: Fix `ea.candidate` Event Handler

**File**: `frontend-react/src/components/panels/EAPanel.tsx`

```diff
        case 'ea.candidate':
          // Add or update candidate in real-time
-          // Backend sends: {run_id, generation, fitness, tests_passed, tests_failed, files_touched}
-          const candidateId = data.id || data.candidate_id || `candidate-${Date.now()}`;
-          const gen = data.generation ?? data.gen ?? 0;
+          // Backend sends: {run_id, id, generation, fitness, tests_passed, tests_failed, files_touched, confidence, security_flags, bench_delta}
+          // Note: chromosome data is NOT included in the event, fetch from /ea/status if needed
+          const candidateId = data.id || `candidate-${Date.now()}`;
+          const gen = data.generation ?? 0;
          const newCandidate: EACandidate = {
            id: candidateId,
+           run_id: data.run_id,
            generation: gen,
            fitness: data.fitness || 0,
            metrics: {
              tests_passed: data.tests_passed || 0,
              tests_failed: data.tests_failed || 0,
              tests_total: (data.tests_passed || 0) + (data.tests_failed || 0),
-              bench_delta: data.bench_delta || data.bench_improvement || 0,
+              bench_delta: data.bench_delta || 0,
              confidence: data.confidence || 0,
              files_touched: data.files_touched || 0,
              security_flags: data.security_flags || 0,
            },
-            chromosome: {
-              planner_style: data.chromosome?.planner_style || data.planner_style || 'surgical',
-              n_files_cap: data.chromosome?.n_files_cap || data.n_files_cap || 4,
-              test_focus: data.chromosome?.test_focus || 'auto',
-              diff_granularity: data.chromosome?.diff_granularity || 'hunk',
-              reasoning_depth: data.chromosome?.reasoning_depth || 1,
-            },
+            // Chromosome data is not included in ea.candidate event
+            // It will be populated when fetching from /ea/status
+            chromosome: {
+              planner_style: 'surgical',  // Default, will be updated from /ea/status
+              n_files_cap: 4,
+              test_focus: 'auto',
+              diff_granularity: 'hunk',
+              reasoning_depth: 1,
+            },
          };
          candidatesMapRef.current.set(newCandidate.id, newCandidate);
          setCandidates(Array.from(candidatesMapRef.current.values()));
+         // Fetch full candidate data including chromosome from /ea/status
+         if (runId) {
+           getEAStatus(runId).then((statusData) => {
+             const fullCandidate = statusData.candidates?.find((c: EACandidate) => c.id === candidateId);
+             if (fullCandidate) {
+               candidatesMapRef.current.set(candidateId, fullCandidate);
+               setCandidates(Array.from(candidatesMapRef.current.values()));
+             }
+           }).catch(console.error);
+         }
          break;
```

---

### Fix 4: Update `/ea/status` Response Type

**File**: `frontend-react/src/lib/api.ts`

```diff
    status: (run_id: string) =>
      fetchAPI<{
        run_id: string;
        status: string;
        generation: number;
        best_fitness: number | null;
        best_candidate_id: string | null;
        config: any;
-        candidates: any[];
+        candidates: Array<{
+          id: string;
+          run_id?: string;
+          generation: number;
+          chromosome: {
+            planner_style: string;
+            n_files_cap: number;
+            test_focus: string;
+            diff_granularity: string;
+            reasoning_depth: number;
+          };
+          metrics: {
+            tests_passed: number;
+            tests_failed: number;
+            tests_total: number;
+            bench_delta: number;
+            confidence: number;
+            files_touched: number;
+            security_flags: number;
+          };
+          fitness: number;
+          artifacts?: {
+            plan_id?: string | null;
+            worktree_path?: string | null;
+            diff_path?: string | null;
+            log_path?: string | null;
+            error?: string | null;
+          };
+          created_at?: string | null;
+        }>;
        source: string;
        degraded: boolean;
      }>(`/ea/status?run_id=${encodeURIComponent(run_id)}`),
```

---

## 6. Recommendations

1. **Update Frontend Types**: Add `artifacts` and `created_at` to `EACandidate` interface.
2. **Fix WebSocket Handlers**: Remove expectations for fields not sent by backend (`best_fitness`, `mean_fitness`, `chromosome` in events).
3. **Use API Polling**: For fitness metrics and chromosome data, fetch from `/ea/status` instead of expecting them in WebSocket events.
4. **Remove Fallback Fields**: Remove unused fallback fields (`data.gen`, `data.candidate_id`, `data.bench_improvement`).
5. **Add Type Safety**: Use explicit types instead of `any[]` for candidates array.

---

**Report Generated**: 2024-12-27
**Status**: ✅ **Contract Defined** | ⚠️ **Mismatches Identified** | ✅ **Fixes Provided**

