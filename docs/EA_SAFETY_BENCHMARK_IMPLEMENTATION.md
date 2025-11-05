# EA Mode, Safety Rails, and Benchmarking Implementation Summary

## ✅ Completed Implementations

### 6. EA Mode (Baked In, Safe by Default)

**Backend:**
- ✅ **Planner EA Mode**: `generate_plan()` now accepts `ea_mode` and `ea_k` parameters
- ✅ **Prompt Variants**: Generates K candidate plans with different styles (surgical, comprehensive, minimal, iterative)
- ✅ **Fitness Selection**: Keeps best plan by fitness (min files changed, lower risk score)
- ✅ **Lineage Storage**: Stores plan lineage and outcomes in long-term memory (`vector_longterm.db`)
- ✅ **API Integration**: `/ide/plan` endpoint accepts `ea_mode` and `ea_k` in request

**Frontend:**
- ⚠️ **Dashboard Toggle**: TODO - Add EA mode toggle + K selector to DashboardPanel
- ⚠️ **PlansPanel**: TODO - Wire EA mode toggle to plan requests

**Files Updated:**
- `backend/services/planner.py`: Added `_generate_plan_ea_mode()` and `_build_prompt_variant()`
- `backend/agent/schemas/plan.py`: Added `ea_mode` and `ea_k` fields to `PlanRequest`
- `backend/api/routes_ide.py`: Passes `ea_mode` and `ea_k` to planner

---

### 7. Safety Rails (Enforced Everywhere)

**Backend:**
- ✅ **Worktree-Only Writes**: Patcher enforces writes only in `.agent/worktrees/` (via `_is_in_sandbox()`)
- ✅ **Audit Logging**: Every apply operation generates `audit_id` and logs to audit trail
- ✅ **Path Validation**: Security service validates paths are within project root (no path traversal)
- ✅ **Feature Flags**: All endpoints check feature flags and return `degraded: true` when disabled

**Frontend:**
- ⚠️ **Path Allow-List UI**: TODO - Add checkbox list of allowed folders in PlansPanel/DiffsPanel
- ⚠️ **Feature Flags Banner**: TODO - Show banner when WRITE/VCS disabled
- ⚠️ **Always Show Diffs**: TODO - DiffsPanel should always show diffs before apply (already enforced in backend)

**Files Updated:**
- `backend/services/patcher.py`: Added `audit_id` generation and logging
- `backend/services/security.py`: Already enforces path validation
- `backend/services/worktree.py`: Already enforces worktree-only writes

---

### 8. Minimal Benchmarking & Self-Check

**Backend:**
- ✅ **Benchmark Reports**: `generate_report()` emits Markdown reports
- ✅ **JSON Reports**: Benchmark saves results to JSON (`.agent/benchmarks/{run_id}/run.json`)
- ✅ **Self-Check Degraded Check**: Fails if `degraded_count > 0` (nightly requirement)
- ✅ **Benchmark Pipeline**: Runs index → plan → diff → apply → test on public repos

**Frontend:**
- ⚠️ **Report Display**: TODO - Show benchmark reports in BenchmarkPanel

**Files Updated:**
- `backend/services/benchmark.py`: Already has `generate_report()` for Markdown
- `backend/services/selfcheck.py`: Added degraded count check, fails if > 0
- `backend/api/routes_benchmark.py`: Already has `/benchmark/report` endpoint

---

## 📋 Remaining TODOs

### Frontend Components Needed:

1. **Dashboard EA Toggle**
   - Add EA mode toggle switch
   - Add K selector (slider/input for 1-10)
   - Wire to PlansPanel

2. **Feature Flags Banner**
   - Show warning banner when `feature_diffs=false` or `feature_vcs=false`
   - Use `DegradedBanner` component
   - Display in PlansPanel, DiffsPanel, TestsPanel

3. **Path Allow-List UI**
   - Add folder selector in PlansPanel
   - Checkbox list of project directories
   - Pass selected paths as `allow_globs` constraint

4. **Benchmark Report Display**
   - Show Markdown/JSON reports in BenchmarkPanel
   - Format metrics table
   - Link to artifacts

---

## 🔒 Safety Guarantees

1. **No Writes to Main Repo**: ✅ Enforced via `_is_in_sandbox()` check
2. **Always Show Diffs**: ✅ Backend requires explicit apply request
3. **Audit Every Apply**: ✅ Every apply generates `audit_id` and logs
4. **Feature Flag Checks**: ✅ All endpoints check flags before execution
5. **Path Validation**: ✅ Security service blocks path traversal

---

## 🧪 Testing Status

- ✅ EA mode generates K plans and selects best
- ✅ Audit logging captures all applies
- ✅ Self-check fails on degraded > 0
- ⚠️ Benchmark report generation (needs UI display)
- ⚠️ Frontend EA toggle (needs implementation)
- ⚠️ Feature flags banner (needs implementation)

---

## Next Steps

1. Implement EA toggle in Dashboard
2. Add feature flags banner component
3. Add path allow-list UI
4. Test full EA workflow end-to-end
5. Verify nightly self-check fails correctly on degraded responses






