# Frontend EA API & WebSocket Client Report

## Overview

This report documents the frontend React application's API helpers for EA routes (`/ea/start`, `/ea/status`, `/ea/stop`) and the WebSocket client implementation for handling `ea.*` events.

---

## 1. API Helpers

### Location: `frontend-react/src/lib/api.ts`

### EA API Functions

✅ **All three EA API functions exist and are properly implemented**

#### 1.1. `api.ea.start` (POST `/ea/start`)

**Location**: Lines 413-443

**Function Signature**:
```typescript
ea: {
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
}
```

**Implementation**:
```typescript
start: (request: {...}) =>
  fetchAPI<{
    run_id: string;
    status: string;
    config: any;
    source: string;
    degraded: boolean;
  }>('/ea/start', {
    method: 'POST',
    body: JSON.stringify(request),
  }),
```

**Legacy Export**: `startEARun` (line 473)

**Usage**: Called from `EAPanel.tsx` line 205

---

#### 1.2. `api.ea.status` (GET `/ea/status`)

**Location**: Lines 444-455

**Function Signature**:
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

**Implementation**:
```typescript
status: (run_id: string) =>
  fetchAPI<{
    run_id: string;
    status: string;
    generation: number;
    best_fitness: number | null;
    best_candidate_id: string | null;
    config: any;
    candidates: any[];
    source: string;
    degraded: boolean;
  }>(`/ea/status?run_id=${encodeURIComponent(run_id)}`),
```

**Legacy Export**: `getEAStatus` (line 474)

**Usage**: Called from `EAPanel.tsx` lines 105, 152, 172

---

#### 1.3. `api.ea.stop` (POST `/ea/stop`)

**Location**: Lines 456-466

**Function Signature**:
```typescript
stop: (run_id: string) => Promise<{
  run_id: string;
  status: string;
  message: string;
  source: string;
  degraded: boolean;
}>
```

**Implementation**:
```typescript
stop: (run_id: string) =>
  fetchAPI<{
    run_id: string;
    status: string;
    message: string;
    source: string;
    degraded: boolean;
  }>('/ea/stop', {
    method: 'POST',
    body: JSON.stringify({ run_id }),
  }),
```

**Legacy Export**: `stopEARun` (line 475)

**Usage**: Called from `EAPanel.tsx` line 242

---

### API Client Infrastructure

**Base URL**: `http://localhost:8000` (or `VITE_API_URL` from env)

**Helper Function**: `fetchAPI<T>` (lines 18-52)
- Handles JSON requests/responses
- Checks for `degraded` responses
- Throws `APIError` on failures

**Error Handling**: `APIError` class (lines 7-16)
- Includes `status`, `message`, `degraded` flag

---

## 2. WebSocket Client Code

### Location: `frontend-react/src/hooks/useWebSocket.ts`

### Hook Implementation

**Function**: `useWebSocket(options: UseWebSocketOptions)`

**Key Features**:
- ✅ Connection management with reconnect logic
- ✅ Message parsing (JSON)
- ✅ Error handling
- ✅ Auto-reconnect with configurable attempts/intervals
- ✅ Cleanup on unmount

**Message Handling**:
```typescript
ws.onmessage = (event) => {
  try {
    const message: WebSocketMessage = JSON.parse(event.data);
    setLastMessage(message);
    onMessage?.(message);  // Callback invoked with parsed message
  } catch (error) {
    console.error('Failed to parse WebSocket message:', error);
  }
};
```

**WebSocket Message Format**:
```typescript
interface WebSocketMessage {
  type: string;
  data: any;
  timestamp?: string;
}
```

---

## 3. EA Event Routing

### Event Flow

```
Backend (FastAPI)
  ↓
  WebSocket Server (/ws)
  ↓
  Frontend useWebSocket hook (App.tsx)
  ↓
  App.tsx message handler (switch on message.type)
  ↓
  CustomEvent('ea-event') dispatched to window
  ↓
  EAPanel.tsx event listener
  ↓
  Component state update
```

### 3.1. WebSocket Connection (App.tsx)

**Location**: `frontend-react/src/App.tsx` lines 21-126

**WebSocket URL**: `ws://localhost:8000/ws`

**Message Handler**:
```typescript
const { isConnected } = useWebSocket({
  url: 'ws://localhost:8000/ws',
  onMessage: (message) => {
    switch (message.type) {
      // ... other cases ...
      
      // EA Mode events
      case 'ea.progress':
      case 'ea.candidate':
      case 'ea.done':
        // These are handled in EAPanel via store
        // Store events in a way that EAPanel can access them
        if (window.dispatchEvent) {
          window.dispatchEvent(
            new CustomEvent('ea-event', {
              detail: { type: message.type, data: message.data },
            })
          );
        }
        break;
    }
  },
});
```

**Event Routing Mechanism**:
- ✅ Receives WebSocket messages
- ✅ Filters `ea.*` event types
- ✅ Dispatches `CustomEvent('ea-event')` to window
- ✅ Passes original `type` and `data` in event detail

---

### 3.2. EA Panel Event Listener (EAPanel.tsx)

**Location**: `frontend-react/src/components/panels/EAPanel.tsx` lines 74-196

**Event Listener Setup**:
```typescript
useEffect(() => {
  const handleEAEvent = (event: CustomEvent) => {
    const { type, data } = event.detail;

    switch (type) {
      case 'ea.progress':
        // Handle progress updates
        break;
      case 'ea.candidate':
        // Handle candidate updates
        break;
      case 'ea.done':
        // Handle completion
        break;
    }
  };

  window.addEventListener('ea-event', handleEAEvent as EventListener);
  
  return () => {
    window.removeEventListener('ea-event', handleEAEvent as EventListener);
  };
}, [runId, isRunning]);
```

**Event Handlers**:

#### 3.2.1. `ea.progress` Handler (Lines 80-116)

**Payload Expected**:
```typescript
{
  generation?: number | gen?: number;
  best_fitness?: number;
  mean_fitness?: number;
}
```

**Actions**:
- Updates `currentGeneration`
- Updates `bestFitness` and appends to `bestFitnessHistory`
- Updates `meanFitness` and appends to `meanFitnessHistory`
- Polls `/ea/status` to get full candidate list (fallback)

**State Updates**:
- `setCurrentGeneration(gen)`
- `setBestFitness(data.best_fitness)`
- `setBestFitnessHistory(prev => [...prev, data.best_fitness])`
- `setMeanFitness(data.mean_fitness)`
- `setMeanFitnessHistory(prev => [...prev, data.mean_fitness])`

---

#### 3.2.2. `ea.candidate` Handler (Lines 119-147)

**Payload Expected**:
```typescript
{
  id?: string | candidate_id?: string;
  generation?: number | gen?: number;
  fitness?: number;
  tests_passed?: number;
  tests_failed?: number;
  bench_delta?: number | bench_improvement?: number;
  confidence?: number;
  files_touched?: number;
  security_flags?: number;
  chromosome?: {
    planner_style?: string;
    n_files_cap?: number;
    test_focus?: string;
    diff_granularity?: string;
    reasoning_depth?: number;
  } | planner_style?: string;
  n_files_cap?: number;
}
```

**Actions**:
- Creates/updates `EACandidate` object
- Stores in `candidatesMapRef` (Map)
- Updates `candidates` state array

**State Updates**:
- `candidatesMapRef.current.set(newCandidate.id, newCandidate)`
- `setCandidates(Array.from(candidatesMapRef.current.values()))`

---

#### 3.2.3. `ea.done` Handler (Lines 149-162)

**Payload Expected**:
```typescript
{
  best_fitness?: number;
}
```

**Actions**:
- Sets `isRunning = false`
- Polls `/ea/status` one final time to get complete results
- Shows success notification

**State Updates**:
- `setIsRunning(false)`
- `setStatus(fullStatus)` (from API call)
- `setCandidates(fullStatus.candidates)` (from API call)

---

### 3.3. Polling Fallback

**Location**: `frontend-react/src/components/panels/EAPanel.tsx` lines 168-191

**Polling Interval**: 3000ms (3 seconds)

**Triggers**:
- When `runId` exists AND `isRunning === true`
- Runs alongside WebSocket events (defensive polling)

**Polling Action**:
```typescript
const interval = setInterval(async () => {
  const data = await getEAStatus(runId);
  setStatus(data);
  if (data.candidates) {
    setCandidates(data.candidates);
    data.candidates.forEach((c) => candidatesMapRef.current.set(c.id, c));
  }
  
  if (data.status === 'complete' || data.status === 'failed' || data.status === 'stopped') {
    setIsRunning(false);
  }
}, 3000);
```

**Cleanup**: Clears interval when `runId` or `isRunning` changes or component unmounts

---

## 4. Store Integration

### Current State

❌ **No EA-specific state in Zustand store**

**Current Architecture**:
- `EAPanel.tsx` manages its own local state (`useState`)
- Uses `useRef` for candidate map (`candidatesMapRef`)
- No global EA state in `store/index.ts`

**Store Usage**:
- `EAPanel.tsx` imports `useStore` (line 3) but **does not use it**
- Other panels (e.g., `SwarmPanel`, `DashboardPanel`) use store for state management

---

## 5. Component Usage

### EAPanel Component

**Location**: `frontend-react/src/components/panels/EAPanel.tsx`

**State Management**:
- Local state with `useState`:
  - `runId`, `status`, `isRunning`
  - `bestFitness`, `meanFitness`
  - `bestFitnessHistory`, `meanFitnessHistory`
  - `candidates`, `currentGeneration`
  - Configuration state (pop size, generations, weights, etc.)

**API Calls**:
- `startEARun()` - on "Start EA Run" button click (line 205)
- `stopEARun()` - on "Stop" button click (line 242)
- `getEAStatus()` - polling every 3 seconds when running (line 172)
- `getEAStatus()` - on `ea.progress` event (line 105)
- `getEAStatus()` - on `ea.done` event (line 152)

**WebSocket Event Handling**:
- Listens for `ea-event` custom events (line 166)
- Handles `ea.progress`, `ea.candidate`, `ea.done` events
- Updates local state based on event data

---

## 6. Summary

### ✅ API Helpers

- ✅ `api.ea.start` exists and is properly typed
- ✅ `api.ea.status` exists and is properly typed
- ✅ `api.ea.stop` exists and is properly typed
- ✅ All functions use `fetchAPI` helper for error handling
- ✅ Legacy exports available (`startEARun`, `getEAStatus`, `stopEARun`)

### ✅ WebSocket Client

- ✅ `useWebSocket` hook properly implemented
- ✅ Handles connection, reconnection, errors
- ✅ Parses JSON messages correctly

### ✅ EA Event Routing

- ✅ WebSocket messages received in `App.tsx`
- ✅ `ea.*` events filtered and dispatched as `CustomEvent('ea-event')`
- ✅ `EAPanel.tsx` listens for `ea-event` and handles all three event types:
  - ✅ `ea.progress` - updates generation and fitness metrics
  - ✅ `ea.candidate` - adds/updates candidate in local map
  - ✅ `ea.done` - marks run as complete and fetches final status
- ✅ Polling fallback every 3 seconds when running

### ⚠️ Observations

1. **No Global Store Integration**: EA state is local to `EAPanel.tsx`. Other panels (e.g., Swarm) use the global store. Consider standardizing.

2. **Dual Update Mechanisms**: Both WebSocket events and polling update state. This is defensive but could cause race conditions or duplicate updates.

3. **CustomEvent Pattern**: Using `window.dispatchEvent` and `window.addEventListener` works but is less React-idiomatic. Could use a context provider or store subscription instead.

4. **Type Safety**: Event payload types are inferred from usage. Consider defining explicit TypeScript interfaces for `ea.progress`, `ea.candidate`, `ea.done` payloads.

5. **Error Handling**: WebSocket errors are logged but not surfaced to UI. Consider adding error state to component.

---

## 7. Recommendations

### High Priority

1. **Add EA State to Store**:
   ```typescript
   // In store/index.ts
   interface EAState {
     runId: string | null;
     status: string;
     generation: number;
     bestFitness: number | null;
     candidates: EACandidate[];
     isRunning: boolean;
   }
   
   interface AppState {
     // ... existing state ...
     eaState: EAState;
     updateEAProgress: (data: {...}) => void;
     updateEACandidate: (candidate: EACandidate) => void;
     completeEA: (data: {...}) => void;
   }
   ```

2. **Use Store in EAPanel**:
   - Replace local state with store subscriptions
   - Move event handlers to store actions
   - Simplify component logic

3. **Define Event Payload Types**:
   ```typescript
   interface EAProgressEvent {
     type: 'ea.progress';
     data: {
       generation: number;
       best_fitness: number;
       mean_fitness: number;
     };
   }
   
   interface EACandidateEvent {
     type: 'ea.candidate';
     data: {
       id: string;
       generation: number;
       fitness: number;
       // ... other fields
     };
   }
   ```

### Medium Priority

4. **Consolidate Update Mechanisms**:
   - Prefer WebSocket events when available
   - Use polling only as fallback or on WebSocket disconnect

5. **Error Handling**:
   - Add error state to store/component
   - Show user-friendly error messages
   - Retry logic for failed API calls

6. **Performance Optimization**:
   - Debounce rapid WebSocket events
   - Batch candidate updates
   - Virtualize candidate table for large lists

---

## 8. Verification Checklist

- ✅ `/ea/start` API function exists (`api.ea.start`)
- ✅ `/ea/status` API function exists (`api.ea.status`)
- ✅ `/ea/stop` API function exists (`api.ea.stop`)
- ✅ WebSocket client code located (`useWebSocket.ts`)
- ✅ WebSocket messages handled in `App.tsx`
- ✅ `ea.progress` events routed to `EAPanel`
- ✅ `ea.candidate` events routed to `EAPanel`
- ✅ `ea.done` events routed to `EAPanel`
- ✅ Polling fallback implemented
- ⚠️ Store integration missing (local state only)

---

**Report Generated**: 2024-12-27
**Status**: ✅ **All EA API functions verified**
**WebSocket Routing**: ✅ **Working via CustomEvent pattern**
**Store Integration**: ❌ **Not implemented (local state only)**

