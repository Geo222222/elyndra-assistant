# 🏗️ Architecture Completion Plan
## Executive Summary for Elyndra's Self-Completion

**Role**: I am the Architect, guiding Elyndra to finish the backend and frontend systematically.

---

## 📊 Current State Assessment

### ✅ What's Complete

**Frontend (100% UI Structure)**
- ✅ All 12 panels exist and render
- ✅ Zustand store with all slices
- ✅ API client with all typed methods
- ✅ WebSocket integration
- ✅ Monaco editor integration
- ✅ Layout, Sidebar, Header, Command Palette

**Backend (90% Infrastructure)**
- ✅ All routes registered in `app.py`
- ✅ All service modules exist (29 services)
- ✅ Database schema complete
- ✅ Tool system functional
- ✅ LLM integration with JSON bridge

### 🚧 What Needs Completion

**Backend Services - Stub Implementations**
1. **benchmark.py** - Has simulated stages (needs real pipeline execution)
2. **dag_planner.py** - `_execute_apply()` and `_execute_pr()` are stubs
3. **selfcheck.py** - Simplified implementations (needs real selftest calls)
4. **swarm.py** - May need agent orchestration completion
5. **code_reviewer.py** - Verify full GitHub API integration
6. **self_healer.py** - Verify full implementation

**Frontend - Minor Enhancements**
1. **PlansPanel** - DAG visualization placeholder
2. **AuditPanel** - Export functionality placeholder
3. Some panels may need better error handling

---

## 🎯 Priority Order for Completion

### Phase 1: Core Pipeline Completion (HIGH PRIORITY)
**Goal**: Make the core Plan → Diff → Apply → Test → PR flow fully functional

#### 1.1 Complete `dag_planner.py` 
**Files**: `backend/services/dag_planner.py`
- [ ] Implement `_execute_apply()` to actually apply diffs from DB
- [ ] Implement `_execute_pr()` to create real GitHub PRs
- [ ] Replace stub returns with actual patcher/worktree calls

**Dependencies**: `patcher.py`, `worktree.py`, `code_reviewer.py`

#### 1.2 Verify `benchmark.py` uses real services
**Files**: `backend/services/benchmark.py`
- [ ] Replace `asyncio.sleep()` with actual index service calls
- [ ] Replace simulation with real planner service calls
- [ ] Replace simulation with real differ service calls
- [ ] Use real test runner instead of simulation

**Dependencies**: `vector_index.py`, `planner.py`, `differ.py`, `test_runner.py`

#### 1.3 Complete `selfcheck.py`
**Files**: `backend/services/selfcheck.py`
- [ ] Replace simplified selftest with real `selftest.py` orchestrator
- [ ] Replace simplified benchmark with real `benchmark.py` runner
- [ ] Ensure metrics are real, not simulated

**Dependencies**: `selftest.py`, `benchmark.py`

### Phase 2: Service Verification (MEDIUM PRIORITY)
**Goal**: Ensure all services are fully implemented, not stubs

#### 2.1 Audit all services for stubs
**Action**: Search each service for:
- `# TODO` comments
- `asyncio.sleep()` (simulation)
- `return {"stub": True}` or similar
- Functions that only `pass` or return empty data

#### 2.2 Complete identified stubs
**Files to check**:
- `backend/services/swarm.py`
- `backend/services/code_reviewer.py`
- `backend/services/self_healer.py`
- `backend/services/doc_generator.py`
- `backend/services/security_scanner.py`

### Phase 3: Frontend Polish (LOW PRIORITY)
**Goal**: Complete placeholders and enhance UX

#### 3.1 DAG Visualization
**File**: `frontend-react/src/components/panels/PlansPanel.tsx`
- [ ] Implement DAG graph rendering (use react-flow or similar)
- [ ] Show node dependencies visually
- [ ] Display execution status per node

#### 3.2 Audit Export
**File**: `frontend-react/src/components/panels/AuditPanel.tsx`
- [ ] Add CSV/JSON export functionality
- [ ] Add date range filtering
- [ ] Add search/filter capabilities

---

## 📋 Implementation Strategy

### Step 1: Create Task List for Elyndra
Use the chat interface to give Elyndra this exact task:

```
Task: Complete Phase 1.1 - dag_planner.py
Priority: HIGH
Files: backend/services/dag_planner.py
Requirements:
1. Find _execute_apply() method
2. Replace stub implementation with real patcher service call
3. Load diffs from database using plan_id
4. Apply diffs to worktree using patcher
5. Track applied/rejected hunks
6. Do same for _execute_pr() - use code_reviewer service
7. Ensure proper error handling
8. Add logging for all operations

Dependencies to check:
- backend/services/patcher.py
- backend/services/worktree.py
- backend/services/code_reviewer.py
- backend/db/models.py (for diff storage)
```

### Step 2: Verify Dependencies First
Before Elyndra implements, verify dependencies exist:
- [ ] Check `patcher.py` has `apply_diff()` function
- [ ] Check `worktree.py` has worktree management
- [ ] Check `code_reviewer.py` has PR creation
- [ ] Check database models for diff storage

### Step 3: Systematic Testing
After each completion:
1. Test the service directly
2. Test via API endpoint
3. Test via frontend panel
4. Verify no regressions

---

## 🔍 Specific Tasks for Elyndra

### Task 1: Complete dag_planner.py (HIGH)
```
Complete the stub implementations in backend/services/dag_planner.py:
1. _execute_apply() - Should load diffs from plan and apply to worktree
2. _execute_pr() - Should create actual GitHub PR using code_reviewer service

Requirements:
- Remove all stub/placeholder code
- Use actual service calls
- Handle errors gracefully
- Add proper logging
- Follow existing patterns in the codebase
```

### Task 2: Complete benchmark.py (HIGH)
```
Replace simulated stages in backend/services/benchmark.py with real service calls:
1. Index stage - Call actual vector_index service
2. Plan stage - Call actual planner service  
3. Diff stage - Call actual differ service
4. Apply stage - Call actual patcher service
5. Test stage - Call actual test_runner service

Requirements:
- Remove all asyncio.sleep() calls
- Use real service orchestrators
- Capture actual metrics
- Handle failures appropriately
```

### Task 3: Complete selfcheck.py (HIGH)
```
Replace simplified implementations in backend/services/selfcheck.py:
1. Use real selftest orchestrator instead of simulation
2. Use real benchmark runner instead of simulation
3. Aggregate actual metrics from both

Requirements:
- Import and call actual services
- Remove simulation code
- Ensure metrics are real
```

### Task 4: Verify all services (MEDIUM)
```
Audit all service files in backend/services/ for:
- Stub implementations
- TODO comments
- Simulation code (asyncio.sleep)
- Missing implementations

Files to check:
- swarm.py
- code_reviewer.py
- self_healer.py
- doc_generator.py
- security_scanner.py
```

### Task 5: Frontend DAG visualization (LOW)
```
Implement DAG visualization in PlansPanel:
1. Install react-flow or similar library
2. Render DAG nodes from plan data
3. Show dependencies with edges
4. Display execution status
5. Make interactive (hover, click)
```

---

## 🎯 Success Criteria

### Phase 1 Complete When:
- ✅ `dag_planner.py` has no stubs
- ✅ `benchmark.py` uses real services
- ✅ `selfcheck.py` calls real orchestrators
- ✅ All tests pass
- ✅ No simulation code remains

### Phase 2 Complete When:
- ✅ All services audited
- ✅ All stubs identified and completed
- ✅ All TODO comments resolved (or documented why not)
- ✅ Full integration tests pass

### Phase 3 Complete When:
- ✅ DAG visualization works
- ✅ Audit export works
- ✅ All panels have no placeholder text
- ✅ User experience is polished

---

## 🚀 Next Steps

1. **Immediate**: Start with Task 1 (dag_planner.py)
2. **Today**: Complete Phase 1
3. **This Week**: Complete Phase 2
4. **Next Week**: Complete Phase 3

**Architect's Note**: Elyndra should work systematically, one service at a time, testing after each change.

---

*Generated by Architect - Your guide to completion*
*Date: 2025-11-01*

