# EA State Management Report

## Overview

This report documents the global state management system and proposes an EA (Evolutionary Algorithm) slice for the Zustand store.

---

## 1. Global State Management

### State Management Library

**Library**: Zustand

**Location**: `frontend-react/src/store/index.ts`

**Import**:
```typescript
import { create } from 'zustand';
```

**Pattern**: Single store with multiple slices (not Redux or Context API)

---

## 2. Current State Slices

The store currently defines the following state slices:

| Slice | Interface | Status |
|-------|-----------|--------|
| Dashboard | `DashboardState` | ✅ Present |
| Swarm | `SwarmState` | ✅ Present |
| Files | `FilesState` | ✅ Present |
| Plans | `PlansState` | ✅ Present |
| Diffs | `DiffState` | ✅ Present |
| Tests | `TestsState` | ✅ Present |
| Docs | `DocsState` | ✅ Present |
| Audit | `AuditState` | ✅ Present |
| Review | `ReviewState` | ✅ Present |
| Security | `SecurityState` | ✅ Present |
| Heal | `HealState` | ✅ Present |
| Memory | `MemoryState` | ✅ Present |
| **EA** | **`EAState`** | ❌ **NOT PRESENT** |

---

## 3. EA Slice Status

❌ **EA Slice Does Not Exist**

**Evidence**:
- No `EAState` interface in `frontend-react/src/store/index.ts`
- No `eaState` property in `AppState` interface (line 325)
- No EA-related actions in `useStore` implementation
- `EAPanel.tsx` uses local state (`useState`) instead of store

**Current EA State Management**:
- `EAPanel.tsx` manages state locally with `useState`
- Uses `useRef` for candidate map (`candidatesMapRef`)
- No global EA state available to other components

---

## 4. Proposed EA Slice Interface

Based on the pattern used by other slices (e.g., `SwarmState`, `HealState`) and the requirements, here is a minimal EA slice interface:

### 4.1. EA Candidate Interface

```typescript
export interface EACandidate {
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
  artifacts?: {
    plan_id?: string;
    worktree_path?: string;
    diff_path?: string;
    log_path?: string;
    error?: string;
  };
}
```

### 4.2. EA State Interface

```typescript
// EA slice
export interface EAState {
  runId: string | null;
  gen: number;  // current generation
  best: number | null;  // best fitness
  mean: number | null;  // mean fitness
  candidates: EACandidate[];
  status: 'idle' | 'running' | 'complete' | 'failed' | 'stopped';
  error?: string;
  degraded?: boolean;
  loading: boolean;
}
```

**Shape**: `{ runId, gen, best, mean, candidates, status }` ✅

---

## 5. Where to Register EA Slice

### 5.1. Add to AppState Interface

**Location**: `frontend-react/src/store/index.ts` (after line 467, before UI state)

```typescript
interface AppState {
  // ... existing slices ...
  
  // Heal
  healState: HealState;
  runHeal: (worktreePath: string) => Promise<void>;
  pollHeal: (healId: string) => void;
  toPlanFromHeal: (proposalIndex: number) => void;
  resetHeal: () => void;

  // Memory
  memoryState: MemoryState;
  searchMemory: (q: string) => Promise<void>;
  storeMemory: (item: any) => void;
  fetchMemoryStats: () => Promise<void>;

  // EA (Evolutionary Algorithm) - ADD THIS
  eaState: EAState;
  startEA: (config: {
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
  }) => Promise<void>;
  stopEA: (runId: string) => Promise<void>;
  pollEA: (runId: string) => void;
  updateEAProgress: (data: {
    generation: number;
    best_fitness: number;
    mean_fitness: number;
  }) => void;
  updateEACandidate: (candidate: EACandidate) => void;
  completeEA: (data: {
    best_fitness: number;
    best_candidate_id: string | null;
  }) => void;
  resetEA: () => void;

  // UI state
  sidebarOpen: boolean;
  setSidebarOpen: (open: boolean) => void;
  // ... rest of AppState
}
```

---

### 5.2. Add Implementation to useStore Hook

**Location**: `frontend-react/src/store/index.ts` (after `resetHeal`, before Memory section, around line 1522)

```typescript
export const useStore = create<AppState>((set, get) => ({
  // ... existing implementations ...
  
  resetHeal: () => {
    set({ healState: { issues: [], proposals: [], loading: false } });
  },

  // EA - ADD THIS IMPLEMENTATION
  eaState: {
    runId: null,
    gen: 0,
    best: null,
    mean: null,
    candidates: [],
    status: 'idle',
    loading: false,
  },
  
  startEA: async (config) => {
    try {
      const { default: api } = await import('../lib/api');
      set((state) => ({ 
        eaState: { ...state.eaState, loading: true, status: 'running' } 
      }));
      const result = await api.ea.start(config);
      set((state) => ({
        eaState: {
          ...state.eaState,
          runId: result.run_id,
          gen: 0,
          best: null,
          mean: null,
          candidates: [],
          status: 'running',
          loading: false,
          degraded: result.degraded,
        },
      }));
      // Start polling
      get().pollEA(result.run_id);
    } catch (error) {
      console.error('Failed to start EA:', error);
      set((state) => ({
        eaState: {
          ...state.eaState,
          loading: false,
          status: 'failed',
          error: String(error),
          degraded: error instanceof Error && error.message.includes('degraded'),
        },
      }));
    }
  },
  
  stopEA: async (runId: string) => {
    try {
      const { default: api } = await import('../lib/api');
      await api.ea.stop(runId);
      set((state) => ({
        eaState: {
          ...state.eaState,
          status: 'stopped',
        },
      }));
    } catch (error) {
      console.error('Failed to stop EA:', error);
      set((state) => ({
        eaState: {
          ...state.eaState,
          error: String(error),
        },
      }));
    }
  },
  
  pollEA: (runId: string) => {
    const interval = setInterval(async () => {
      try {
        const { default: api } = await import('../lib/api');
        const status = await api.ea.status(runId);
        set({
          eaState: {
            runId,
            gen: status.generation,
            best: status.best_fitness,
            mean: status.candidates.length > 0
              ? status.candidates.reduce((sum, c) => sum + (c.fitness || 0), 0) / status.candidates.length
              : null,
            candidates: status.candidates || [],
            status: status.status === 'running' ? 'running' : 
                    status.status === 'complete' ? 'complete' :
                    status.status === 'failed' ? 'failed' : 'idle',
            degraded: status.degraded,
            loading: false,
          },
        });
        if (status.status === 'complete' || status.status === 'failed' || status.status === 'stopped') {
          clearInterval(interval);
        }
      } catch (error) {
        console.error('Failed to poll EA:', error);
        clearInterval(interval);
      }
    }, 3000);
  },
  
  updateEAProgress: (data) => {
    set((state) => {
      const candidates = state.eaState.candidates;
      const mean = candidates.length > 0
        ? candidates.reduce((sum, c) => sum + c.fitness, 0) / candidates.length
        : null;
      return {
        eaState: {
          ...state.eaState,
          gen: data.generation,
          best: data.best_fitness,
          mean: data.mean_fitness ?? mean,
        },
      };
    });
  },
  
  updateEACandidate: (candidate) => {
    set((state) => {
      const existingIndex = state.eaState.candidates.findIndex((c) => c.id === candidate.id);
      const candidates = existingIndex >= 0
        ? state.eaState.candidates.map((c, i) => i === existingIndex ? candidate : c)
        : [...state.eaState.candidates, candidate];
      
      // Update best if needed
      const best = Math.max(...candidates.map((c) => c.fitness));
      const mean = candidates.length > 0
        ? candidates.reduce((sum, c) => sum + c.fitness, 0) / candidates.length
        : null;
      
      return {
        eaState: {
          ...state.eaState,
          candidates,
          best: state.eaState.best === null ? best : Math.max(state.eaState.best, best),
          mean,
        },
      };
    });
  },
  
  completeEA: (data) => {
    set((state) => ({
      eaState: {
        ...state.eaState,
        status: 'complete',
        best: data.best_fitness,
        loading: false,
      },
    }));
  },
  
  resetEA: () => {
    set({
      eaState: {
        runId: null,
        gen: 0,
        best: null,
        mean: null,
        candidates: [],
        status: 'idle',
        loading: false,
      },
    });
  },

  // Memory
  memoryState: {
    // ... rest of implementation
  },
}));
```

---

## 6. Integration with WebSocket Events

### Update App.tsx to Update EA State

**Location**: `frontend-react/src/App.tsx` (lines 99-111)

**Current**:
```typescript
case 'ea.progress':
case 'ea.candidate':
case 'ea.done':
  // These are handled in EAPanel via store
  if (window.dispatchEvent) {
    window.dispatchEvent(
      new CustomEvent('ea-event', {
        detail: { type: message.type, data: message.data },
      })
    );
  }
  break;
```

**Updated** (recommended):
```typescript
case 'ea.progress':
  const { updateEAProgress } = useStore.getState();
  updateEAProgress({
    generation: message.data.generation ?? message.data.gen ?? 0,
    best_fitness: message.data.best_fitness ?? 0,
    mean_fitness: message.data.mean_fitness ?? 0,
  });
  // Still dispatch event for backwards compatibility
  if (window.dispatchEvent) {
    window.dispatchEvent(
      new CustomEvent('ea-event', {
        detail: { type: message.type, data: message.data },
      })
    );
  }
  break;

case 'ea.candidate':
  const { updateEACandidate } = useStore.getState();
  updateEACandidate({
    id: message.data.id || message.data.candidate_id || `candidate-${Date.now()}`,
    generation: message.data.generation ?? message.data.gen ?? 0,
    fitness: message.data.fitness || 0,
    metrics: {
      tests_passed: message.data.tests_passed || 0,
      tests_failed: message.data.tests_failed || 0,
      tests_total: (message.data.tests_passed || 0) + (message.data.tests_failed || 0),
      bench_delta: message.data.bench_delta || message.data.bench_improvement || 0,
      confidence: message.data.confidence || 0,
      files_touched: message.data.files_touched || 0,
      security_flags: message.data.security_flags || 0,
    },
    chromosome: {
      planner_style: message.data.chromosome?.planner_style || message.data.planner_style || 'surgical',
      n_files_cap: message.data.chromosome?.n_files_cap || message.data.n_files_cap || 4,
      test_focus: message.data.chromosome?.test_focus || 'auto',
      diff_granularity: message.data.chromosome?.diff_granularity || 'hunk',
      reasoning_depth: message.data.chromosome?.reasoning_depth || 1,
    },
  });
  if (window.dispatchEvent) {
    window.dispatchEvent(
      new CustomEvent('ea-event', {
        detail: { type: message.type, data: message.data },
      })
    );
  }
  break;

case 'ea.done':
  const { completeEA } = useStore.getState();
  completeEA({
    best_fitness: message.data.best_fitness || 0,
    best_candidate_id: message.data.best_candidate_id || null,
  });
  if (window.dispatchEvent) {
    window.dispatchEvent(
      new CustomEvent('ea-event', {
        detail: { type: message.type, data: message.data },
      })
    );
  }
  break;
```

---

## 7. Update EAPanel to Use Store

**Location**: `frontend-react/src/components/panels/EAPanel.tsx`

**Replace local state**:
```typescript
// Remove these local state hooks:
// const [runId, setRunId] = useState<string | null>(null);
// const [status, setStatus] = useState<EARunStatus | null>(null);
// const [isRunning, setIsRunning] = useState(false);
// const [bestFitnessHistory, setBestFitnessHistory] = useState<number[]>([]);
// const [meanFitnessHistory, setMeanFitnessHistory] = useState<number[]>([]);
// const [candidates, setCandidates] = useState<EACandidate[]>([]);
// const [currentGeneration, setCurrentGeneration] = useState(0);
// const [bestFitness, setBestFitness] = useState<number | null>(null);
// const [meanFitness, setMeanFitness] = useState<number | null>(null);

// Replace with store subscription:
const { eaState, startEA, stopEA, resetEA } = useStore();
const { runId, gen, best, mean, candidates, status } = eaState;
const isRunning = status === 'running';
```

**Update handlers**:
```typescript
const handleStart = async () => {
  if (!goal || !projectRoot) {
    showNotification('error', 'Goal and project root are required');
    return;
  }

  try {
    await startEA({
      goal,
      project_root: projectRoot,
      pop_size: popSize,
      generations,
      mutation_rate: mutationRate,
      crossover_rate: crossoverRate,
      elitism,
      max_concurrency: maxConcurrency,
      weights: {
        tests: weightsTests,
        bench: weightsBench,
        conf: weightsConf,
        files: weightsFiles,
        sec: weightsSec,
      },
    });
    showNotification('success', `EA run started: ${eaState.runId}`);
  } catch (error) {
    showNotification('error', `Failed to start EA run: ${error}`);
  }
};

const handleStop = async () => {
  if (!runId) return;
  try {
    await stopEA(runId);
    showNotification('info', 'EA run stopped');
  } catch (error) {
    showNotification('error', `Failed to stop EA run: ${error}`);
  }
};
```

---

## 8. Summary

### Current State

- ✅ **Global State Management**: Zustand (`frontend-react/src/store/index.ts`)
- ❌ **EA Slice**: **NOT PRESENT**
- ⚠️ **EA State Management**: Local state in `EAPanel.tsx`

### Proposed EA Slice Shape

```typescript
{
  runId: string | null;
  gen: number;  // current generation
  best: number | null;  // best fitness
  mean: number | null;  // mean fitness
  candidates: EACandidate[];
  status: 'idle' | 'running' | 'complete' | 'failed' | 'stopped';
  error?: string;
  degraded?: boolean;
  loading: boolean;
}
```

✅ **Shape matches requirements**: `{ runId, gen, best, mean, candidates, status }`

### Registration Points

1. **Add `EAState` interface** (after line 313, before `MemoryState`)
2. **Add `EACandidate` interface** (before `EAState`)
3. **Add to `AppState` interface** (after `memoryState`, before UI state, around line 469)
4. **Implement in `useStore`** (after `resetHeal`, before Memory section, around line 1522)
5. **Update `App.tsx`** WebSocket handler (lines 99-111)
6. **Update `EAPanel.tsx`** to use store instead of local state

---

## 9. Benefits

1. **Consistency**: Matches pattern used by other slices (Swarm, Heal, etc.)
2. **Accessibility**: EA state available to all components
3. **Persistence**: State survives component unmount/remount
4. **Testability**: Easier to test state management logic
5. **Debugging**: Zustand DevTools support
6. **Performance**: Centralized state updates, reduced re-renders

---

**Report Generated**: 2024-12-27
**Status**: ❌ **EA Slice Not Present**
**Recommendation**: ✅ **Proposed minimal EA slice interface ready for implementation**

