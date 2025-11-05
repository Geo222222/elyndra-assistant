# System Audit Report - Resource Exhaustion Issues

**Date**: 2025-11-05  
**Status**: Critical Issues Identified  
**Priority**: High

---

## Executive Summary

The system is experiencing **resource exhaustion** due to multiple unmanaged polling intervals and WebSocket connection issues. The frontend is creating numerous polling intervals that are not being properly tracked or cleaned up, leading to:

1. `ERR_INSUFFICIENT_RESOURCES` errors
2. WebSocket connection failures (`ECONNABORTED`)
3. Multiple duplicate polling requests
4. Performance degradation

---

## Issues Identified

### 🔴 Critical Issues

#### 1. Multiple Untracked Polling Intervals

**Problem**: Several polling functions are creating intervals without proper tracking or cleanup:

- ❌ `pollAutoTask` - Creates intervals without tracking
- ❌ `pollDocs` - Creates intervals without tracking
- ❌ `pollSecurity` - Creates intervals without tracking
- ❌ `pollHeal` - Creates intervals without tracking
- ❌ `pollCycle` - Creates intervals without tracking
- ❌ `DashboardPanel` DAG polling - Creates intervals without tracking
- ❌ `ChatPanel` session polling - Creates intervals without tracking
- ❌ `ProjectsPanel` project polling - Creates intervals without tracking
- ❌ `EAPanel` EA status polling - Creates intervals without tracking

**Impact**: 
- Multiple intervals running simultaneously
- Resource exhaustion (`ERR_INSUFFICIENT_RESOURCES`)
- Failed fetch requests
- Browser/backend overload

**Evidence**:
- Console shows `ERR_INSUFFICIENT_RESOURCES` for `/selfcheck/status?id=...`
- Multiple error messages: `Failed to poll self-check: TypeError: Failed to fetch`
- Stack traces showing `(x168)` - errors repeating 168 times

#### 2. Auto-Start Self-Check Loop

**Problem**: `DashboardPanel.tsx` auto-starts self-check if it hasn't been run (lines 119-129), which could trigger multiple self-checks:

```typescript
useEffect(() => {
  if (!selfCheckStatus.passing && !selfCheckStatus.lastRun) {
    startSelfCheck().catch((error) => {
      // ...
    });
  }
}, [selfCheckStatus.passing, selfCheckStatus.lastRun, startSelfCheck]);
```

**Impact**:
- Multiple self-checks started simultaneously
- Each self-check creates a polling interval
- Resource exhaustion from multiple polling requests

#### 3. WebSocket Connection Instability

**Problem**: WebSocket connections are being aborted (`ECONNABORTED`) repeatedly:

- Vite proxy errors: `ws proxy socket error: Error: write ECONNABORTED`
- Multiple disconnections and reconnections
- Connection timeouts

**Impact**:
- Unstable real-time updates
- Frequent reconnection attempts
- Resource waste from reconnection loops

#### 4. Improvement Loop Running Too Frequently

**Problem**: Improvement loop completes in 0.0s and runs immediately on startup, potentially blocking or interfering with other operations.

**Evidence**:
- Backend logs show improvement cycles completing in 0.0s
- Loop runs immediately during startup
- May be interfering with WebSocket initialization

---

## Root Cause Analysis

### Primary Causes

1. **Incomplete Polling Interval Management**
   - Only `pollSelfCheck` and `pollBenchmark` were fixed to track intervals
   - Other polling functions (`pollAutoTask`, `pollDocs`, etc.) were not updated
   - Component-level polling (DashboardPanel, ChatPanel, etc.) was not tracked

2. **Missing Cleanup in useEffect Hooks**
   - Many `useEffect` hooks create intervals but don't properly clean them up
   - Component unmounting doesn't clear intervals
   - State changes trigger new intervals without clearing old ones

3. **Auto-Start Logic Without Guards**
   - DashboardPanel auto-starts self-check without checking if one is already running
   - Multiple components can trigger the same operation simultaneously

4. **Backend Startup Timing**
   - Improvement loop starts immediately during startup
   - May be blocking WebSocket initialization
   - Fixed in previous commit but may need verification

---

## Fixes Required

### 1. Track All Polling Intervals

**Action**: Add all polling intervals to `pollingIntervals` state:

```typescript
pollingIntervals?: {
  selfcheck?: NodeJS.Timeout;
  benchmark?: NodeJS.Timeout;
  autotask?: NodeJS.Timeout;      // ADD
  docs?: NodeJS.Timeout;          // ADD
  security?: NodeJS.Timeout;      // ADD
  heal?: NodeJS.Timeout;          // ADD
  cycle?: NodeJS.Timeout;         // ADD
  dagTimeline?: NodeJS.Timeout;   // ADD
  chatSessions?: NodeJS.Timeout;  // ADD
  projects?: NodeJS.Timeout;      // ADD
  eaStatus?: NodeJS.Timeout;      // ADD
};
```

### 2. Fix All Polling Functions

**Files to Update**:
- `frontend-react/src/store/index.ts`:
  - `pollAutoTask` - Add interval tracking
  - `pollDocs` - Add interval tracking
  - `pollSecurity` - Add interval tracking
  - `pollHeal` - Add interval tracking
  - `pollCycle` - Add interval tracking
- `frontend-react/src/components/panels/DashboardPanel.tsx`:
  - DAG polling - Track interval
- `frontend-react/src/components/panels/ChatPanel.tsx`:
  - Session polling - Track interval
- `frontend-react/src/components/panels/ProjectsPanel.tsx`:
  - Project polling - Track interval
- `frontend-react/src/components/panels/EAPanel.tsx`:
  - EA status polling - Track interval

### 3. Fix Auto-Start Logic

**Action**: Add guard to prevent multiple simultaneous self-checks:

```typescript
useEffect(() => {
  // Check if self-check is already running
  if (!selfCheckStatus.passing && !selfCheckStatus.lastRun && !dashboard.selfcheck?.runId) {
    startSelfCheck().catch((error) => {
      // ...
    });
  }
}, [selfCheckStatus.passing, selfCheckStatus.lastRun, dashboard.selfcheck?.runId, startSelfCheck]);
```

### 4. Verify WebSocket Connection

**Action**: Ensure WebSocket is properly initialized and stable:
- Check backend WebSocket endpoint is ready
- Verify Vite proxy configuration
- Ensure connection timeout is appropriate

---

## Implementation Priority

1. **P0 - Critical** (Immediate):
   - Fix all polling interval tracking
   - Add cleanup in all useEffect hooks
   - Fix auto-start guard

2. **P1 - High** (Today):
   - Verify WebSocket stability
   - Test resource usage after fixes
   - Monitor for any remaining issues

3. **P2 - Medium** (This Week):
   - Add monitoring/logging for polling intervals
   - Add resource usage metrics
   - Optimize polling frequencies

---

## Testing Plan

### After Fixes

1. **Resource Usage Test**:
   - Monitor browser console for `ERR_INSUFFICIENT_RESOURCES`
   - Check network tab for duplicate requests
   - Verify polling intervals are properly cleaned up

2. **WebSocket Stability Test**:
   - Monitor WebSocket connection status
   - Verify no repeated disconnections
   - Check for `ECONNABORTED` errors

3. **Polling Test**:
   - Start multiple operations simultaneously
   - Verify only one polling interval per operation
   - Verify intervals are cleared on completion

4. **Auto-Start Test**:
   - Verify only one self-check starts at a time
   - Check for duplicate self-check requests
   - Verify polling stops when complete

---

## Expected Outcomes

After fixes:
- ✅ No `ERR_INSUFFICIENT_RESOURCES` errors
- ✅ Stable WebSocket connections
- ✅ Proper cleanup of all polling intervals
- ✅ Single self-check runs at a time
- ✅ Improved performance and stability

---

## Files to Modify

1. `frontend-react/src/store/index.ts` - Add interval tracking for all polling functions
2. `frontend-react/src/components/panels/DashboardPanel.tsx` - Fix DAG polling and auto-start guard
3. `frontend-react/src/components/panels/ChatPanel.tsx` - Track session polling
4. `frontend-react/src/components/panels/ProjectsPanel.tsx` - Track project polling
5. `frontend-react/src/components/panels/EAPanel.tsx` - Track EA status polling

---

**Status**: Ready for implementation

