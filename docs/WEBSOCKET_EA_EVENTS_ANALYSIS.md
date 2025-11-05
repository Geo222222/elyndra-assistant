# WebSocket Server & EA Events Analysis

## WebSocket Server Location

### Server Implementation
- **File**: `backend/api/routes_ws.py`
- **Endpoint**: `WEBSOCKET /ws`
- **Function**: `websocket_endpoint()`
- **Location**: Lines 14-124 (note: duplicate code at lines 138-248 should be removed)

### WebSocket Emitter/Broadcaster

**Location**: `backend/services/events.py`

#### EventBroadcaster Class
- **Class**: `EventBroadcaster` (lines 99-128)
- **Purpose**: Broadcasts events to multiple WebSocket connections
- **Key Methods**:
  - `register(key: str, stream: EventStream)` - Register a stream to a channel
  - `unregister(key: str, stream: EventStream)` - Unregister a stream
  - `broadcast(key: str, event_type: str, data: dict[str, Any])` - Broadcast to all registered streams

#### EventStream Class
- **Class**: `EventStream` (lines 15-96)
- **Purpose**: Manages individual WebSocket connection
- **Key Method**:
  - `send_event(event_type: str, data: dict[str, Any])` - Sends event to client
  - Event format: `{"type": event_type, **data}`

#### Global Broadcaster Instance
- **Function**: `get_broadcaster()` (lines 135-140)
- **Returns**: Singleton `EventBroadcaster` instance

---

## EA Event Channel/Name Format

### Event Channels Used by EA

EA events are broadcast to **two channels**:

1. **EA-specific channel**: `f"ea_{run_id}"`
   - Example: `"ea_abc12345"` (where `abc12345` is the run_id)
   - Registered by: EA-specific clients (if any)

2. **General channel**: `"general"`
   - Used by all WebSocket clients (registered in `/ws` endpoint)
   - All EA events are also broadcast here

### Event Name Format

EA uses **dot-prefixed event names**:
- `ea.progress` - Generation progress updates
- `ea.candidate` - Individual candidate evaluation results
- `ea.done` - Run completion (success or failure)

**Note**: Event names use `ea.` prefix to distinguish from other system events.

---

## EA Event Payload Schemas

### 1. `ea.progress` Event

**Emitted Locations**:
- `backend/agent/ea/engine.py`:
  - Line 57-65: Initialization (generation 0, stage "init")
  - Line 77-85: Generation start (stage "evaluate")
  - Line 123-132: Generation complete (with fitness metrics)

**Payload Schema**:

```python
{
    "type": "ea.progress",  # Added by EventStream.send_event()
    "run_id": str,           # EA run ID (8-char UUID)
    "generation": int,       # Generation number (0-indexed)
    "stage": str,            # Stage: "init" | "evaluate"
    "message": str,          # Human-readable message
    # Optional fields (present in generation complete events):
    "best_fitness": float,   # Best fitness in current generation
    "mean_fitness": float,   # Mean fitness in current generation
    "source": "system",      # Always "system" (added by _emit_event)
}
```

**Example Payloads**:

**Initialization**:
```json
{
  "type": "ea.progress",
  "run_id": "abc12345",
  "generation": 0,
  "stage": "init",
  "message": "Initializing EA run",
  "source": "system"
}
```

**Generation Start**:
```json
{
  "type": "ea.progress",
  "run_id": "abc12345",
  "generation": 2,
  "stage": "evaluate",
  "message": "Evaluating generation 3",
  "source": "system"
}
```

**Generation Complete**:
```json
{
  "type": "ea.progress",
  "run_id": "abc12345",
  "generation": 2,
  "best_fitness": 0.85,
  "mean_fitness": 0.72,
  "message": "Generation 3 complete",
  "source": "system"
}
```

---

### 2. `ea.candidate` Event

**Emitted Location**:
- `backend/agent/ea/engine.py`, line 337-351: After candidate evaluation completes

**Payload Schema**:

```python
{
    "type": "ea.candidate",      # Added by EventStream.send_event()
    "run_id": str,                # EA run ID
    "id": str,                    # Candidate ID (from DB)
    "generation": int,            # Generation number
    "fitness": float,             # Calculated fitness score
    "tests_passed": int,          # Number of tests passed
    "tests_failed": int,          # Number of tests failed
    "files_touched": int,         # Number of files modified
    "confidence": float,          # Confidence score (1.0 - risk_score)
    "security_flags": int,        # Number of security issues (0 if clean)
    "bench_delta": float,         # Benchmark improvement delta (-0.5 to +0.5)
    "source": "system",           # Always "system"
}
```

**Example Payload**:

```json
{
  "type": "ea.candidate",
  "run_id": "abc12345",
  "id": "candidate_xyz789",
  "generation": 2,
  "fitness": 0.87,
  "tests_passed": 45,
  "tests_failed": 2,
  "files_touched": 4,
  "confidence": 0.92,
  "security_flags": 0,
  "bench_delta": 0.12,
  "source": "system"
}
```

---

### 3. `ea.done` Event

**Emitted Locations**:
- `backend/agent/ea/engine.py`:
  - Line 149-158: Run completed successfully
  - Line 170-177: Run failed with error

**Payload Schema**:

**Success Payload**:
```python
{
    "type": "ea.done",
    "run_id": str,            # EA run ID
    "status": "complete",     # Status: "complete" | "failed"
    "best_fitness": float,    # Best fitness from all generations
    "source": "system",       # Always "system"
}
```

**Failure Payload**:
```python
{
    "type": "ea.done",
    "run_id": str,            # EA run ID
    "status": "failed",       # Status: "failed"
    "error": str,             # Error message
    "source": "system",       # Always "system"
}
```

**Example Payloads**:

**Success**:
```json
{
  "type": "ea.done",
  "run_id": "abc12345",
  "status": "complete",
  "best_fitness": 0.89,
  "source": "system"
}
```

**Failure**:
```json
{
  "type": "ea.done",
  "run_id": "abc12345",
  "status": "failed",
  "error": "Test execution failed: timeout",
  "source": "system"
}
```

---

## Event Emission Flow

### Backend Flow

1. **EA Engine** (`backend/agent/ea/engine.py`):
   ```python
   # Lines 370-384: _emit_event() method
   async def _emit_event(self, event_type: str, data: dict[str, Any]) -> None:
       event_data = {**data, "source": "system", "run_id": self.run_id}
       
       # Broadcast to EA-specific channel
       await self.broadcaster.broadcast(
           f"ea_{self.run_id}",  # Channel: "ea_{run_id}"
           event_type,             # Event: "ea.progress", "ea.candidate", "ea.done"
           event_data,              # Payload
       )
       
       # Also broadcast to general channel
       await self.broadcaster.broadcast(
           "general",              # Channel: "general"
           event_type,              # Same event type
           event_data,              # Same payload
       )
   ```

2. **EventBroadcaster** (`backend/services/events.py`):
   ```python
   # Lines 119-128: broadcast() method
   async def broadcast(self, key: str, event_type: str, data: dict[str, Any]) -> None:
       if key not in self.connections:
           return  # No registered streams for this channel
       
       tasks = [
           stream.send_event(event_type, data)
           for stream in self.connections[key]
       ]
       await asyncio.gather(*tasks, return_exceptions=True)
   ```

3. **EventStream** (`backend/services/events.py`):
   ```python
   # Lines 23-39: send_event() method
   async def send_event(self, event_type: str, data: dict[str, Any]) -> None:
       if self._closed or self.websocket.client_state != WebSocketState.CONNECTED:
           return
       
       event = {"type": event_type, **data}  # Merge type into data
       await self.websocket.send_json(event)  # Send JSON to client
   ```

### Frontend Flow

1. **WebSocket Connection** (`frontend-react/src/App.tsx`):
   ```typescript
   // Lines 21-22: Connection to /ws endpoint
   const { isConnected } = useWebSocket({
     url: 'ws://localhost:8000/ws',
     onMessage: (message) => {
       // message.type contains event type (e.g., "ea.progress")
       // message.data contains payload
     }
   });
   ```

2. **EA Panel Handler** (`frontend-react/src/components/panels/EAPanel.tsx`):
   ```typescript
   // Lines 75-164: Event listener
   useEffect(() => {
     const handleEAEvent = (event: CustomEvent) => {
       const { type, data } = event.detail;
       
       switch (type) {
         case 'ea.progress':
           // Handle progress updates
           break;
         case 'ea.candidate':
           // Handle candidate results
           break;
         case 'ea.done':
           // Handle completion
           break;
       }
     };
     
     window.addEventListener('ea-event', handleEAEvent);
   }, []);
   ```

**Note**: The frontend uses CustomEvent dispatching. The WebSocket handler in `App.tsx` should dispatch CustomEvents for EA events.

---

## CORS/WebSocket Origins Configuration

### Backend CORS Configuration

**Location**: `backend/app.py`, lines 64-70

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # ⚠️ Allows all origins
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Current Configuration**:
- ✅ **Allows all origins** (`allow_origins=["*"]`)
- ✅ **Allows credentials** (`allow_credentials=True`)
- ⚠️ **NOT production-ready** (comment says "Configure appropriately for production")

### Frontend Host Configuration

#### WebSocket URLs
1. **General WebSocket** (`frontend-react/src/App.tsx`, line 22):
   ```typescript
   url: 'ws://localhost:8000/ws',
   ```

2. **Chat WebSocket** (`frontend-react/src/components/panels/ChatPanel.tsx`, line 87):
   ```typescript
   url: `ws://localhost:8000/chat/stream?session_id=${sessionId}`,
   ```

3. **Vite Proxy** (`frontend-react/vite.config.ts`, lines 17-21):
   ```typescript
   proxy: {
     '/api': {
       target: 'http://localhost:8000',
       changeOrigin: true,
     },
     '/ws': {
       target: 'ws://localhost:8000',
       ws: true,
     },
   }
   ```

#### API Base URL
**Location**: `frontend-react/src/lib/api.ts`, line 5

```typescript
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000';
```

**Environment Variable**: `VITE_API_URL` (defaults to `http://localhost:8000`)

---

## Alignment Analysis

### ✅ Current Alignment Status

| Component | Backend | Frontend | Status |
|-----------|---------|----------|--------|
| **HTTP Origin** | `*` (all) | `http://localhost:8000` | ✅ Aligned |
| **WS Origin** | `*` (all) | `ws://localhost:8000` | ✅ Aligned |
| **Credentials** | Enabled | N/A | ✅ Compatible |
| **Headers** | `*` (all) | Default | ✅ Compatible |

### ⚠️ Issues & Recommendations

#### 1. **CORS allows all origins** (Security Risk)
- **Current**: `allow_origins=["*"]`
- **Risk**: Any origin can connect (XSS risk)
- **Recommendation**:
  ```python
  allow_origins=[
      "http://localhost:5173",  # Vite dev server
      "http://localhost:3000",  # Alternative dev port
      "http://127.0.0.1:5173",  # Alternative localhost
  ]
  ```

#### 2. **Hardcoded URLs in frontend**
- **Current**: Hardcoded `ws://localhost:8000` and `http://localhost:8000`
- **Issue**: Won't work in production or different environments
- **Recommendation**: Use environment variables consistently:
  ```typescript
  const WS_URL = import.meta.env.VITE_WS_URL || 'ws://localhost:8000';
  const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000';
  ```

#### 3. **WebSocket protocol mismatch** (Potential Issue)
- **Backend**: No explicit WS protocol enforcement
- **Frontend**: Uses `ws://` (non-SSL)
- **Issue**: Won't work over HTTPS/WSS
- **Recommendation**: Support both `ws://` and `wss://` based on environment:
  ```typescript
  const protocol = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
  const host = import.meta.env.VITE_API_URL?.replace(/^https?:\/\//, '') || 'localhost:8000';
  const wsUrl = `${protocol}//${host}/ws`;
  ```

#### 4. **No WebSocket origin validation**
- **Current**: CORS handles HTTP, but WebSocket origin validation is separate
- **Issue**: WebSocket connections bypass CORS
- **Recommendation**: Add origin validation in WebSocket endpoint:
  ```python
  @router.websocket("/ws")
  async def websocket_endpoint(websocket: WebSocket) -> None:
      origin = websocket.headers.get("origin")
      allowed_origins = ["http://localhost:5173", "http://localhost:3000"]
      if origin not in allowed_origins:
          await websocket.close(code=1008, reason="Origin not allowed")
          return
      await websocket.accept()
  ```

---

## Summary

### WebSocket Server
- **Location**: `backend/api/routes_ws.py`, `backend/services/events.py`
- **Endpoint**: `WEBSOCKET /ws`
- **Emitter**: `EventBroadcaster` singleton

### EA Event Channels
- **Format**: `f"ea_{run_id}"` (EA-specific) + `"general"` (all clients)
- **Names**: `ea.progress`, `ea.candidate`, `ea.done`

### Event Payloads
- ✅ **Well-defined schemas** with required and optional fields
- ✅ **Consistent structure** across all events
- ✅ **Includes metadata** (`source`, `run_id`)

### CORS/WS Origins
- ✅ **Currently aligned** (allows all origins)
- ⚠️ **Security risk** (too permissive)
- ⚠️ **Hardcoded URLs** in frontend
- ⚠️ **No WS origin validation**

### Recommendations Priority

1. **High**: Restrict CORS origins to frontend host(s)
2. **High**: Use environment variables for API/WS URLs
3. **Medium**: Add WebSocket origin validation
4. **Medium**: Support WSS for production
5. **Low**: Remove duplicate code in `routes_ws.py`

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

