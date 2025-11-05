# Phase 3.1: Self-Test Harness - Complete ✅

## 🎯 Purpose

Enable the agent to **prove itself** by running a complete end-to-end test:
1. Generate a small test repository
2. Create a change plan
3. Generate diffs
4. Apply patches in an isolated worktree
5. Run tests
6. Optionally commit and create PR

**All without touching the main repository.**

---

## 🔧 Implementation

### Feature Flag
- ✅ `FEATURE_SELFTEST=false` (default OFF)
- ✅ When OFF: returns 404 with `{degraded:true, "source":"system"}`

### New Routes

#### `POST /selftest/run`
Orchestrate the complete self-test loop.

**Request**:
```json
{
  "scenario": "hello-cli-fib",
  "base_branch": "main",
  "options": {
    "commit": true,
    "open_pr": false
  },
  "llm": {
    "enabled": true,
    "provider": "anthropic",
    "model_id": "claude-3-5-sonnet-20241022"
  }
}
```

**Response**:
```json
{
  "run_id": "abc123",
  "stages": [
    "prepare",
    "baseline_tests",
    "plan",
    "diff",
    "apply",
    "tests",
    "commit",
    "open_pr",
    "complete"
  ],
  "degraded": false,
  "source": "system"
}
```

#### `GET /selftest/status?run_id=...`
Get current status and artifacts.

**Response**:
```json
{
  "run_id": "abc123",
  "stage": "tests",
  "success": true,
  "artifacts": {
    "plan_id": "uuid",
    "worktree_path": ".agent/worktrees/selftest-abc123",
    "baseline_tests": {"passed": 5, "failed": 0},
    "final_tests": {"passed": 8, "failed": 0, "coverage": 95},
    "applied_files": ["app/hello.py", "tests/test_hello.py"],
    "patch_stats": {"additions": 25, "deletions": 10}
  },
  "audit_ref": ".agent/audit/audit_20251101.jsonl",
  "degraded": false,
  "source": "system"
}
```

#### `DELETE /selftest/cleanup?run_id=...`
Remove test worktree.

**Response**:
```json
{
  "run_id": "abc123",
  "status": "cleaned",
  "source": "system"
}
```

---

## 📋 Test Scenarios

### Scenario 1: `hello-cli-fib`
**Description**: Add CLI entrypoint with iterative fibonacci

**Initial Files**:
- `app/hello.py` - Simple fibonacci (recursive) + word_count
- `tests/test_hello.py` - 5 unit tests
- `pyproject.toml` - pytest dependency
- `README.md` - Scenario description

**Goal**:
> Add CLI entrypoint to app/hello.py with --n arg; refactor fibonacci to iterative; update tests for edge cases; add one negative test.

**Expected Changes**:
- Add `if __name__ == "__main__"` block with argparse
- Refactor `fibonacci()` to iterative
- Add edge case tests (large n, negative n)

### Scenario 2: `wordcount-cli`
**Description**: Add CLI with --file to count words

**Initial Files**:
- `app/counter.py` - Simple word counter
- `tests/test_counter.py` - 3 unit tests
- `pyproject.toml` - pytest dependency
- `README.md` - Scenario description

**Goal**:
> Add CLI entrypoint to app/counter.py with --file argument to read and count words from a file; add tests for empty file, unicode characters, and large input.

**Expected Changes**:
- Add CLI with file reading
- Handle empty files, unicode, large inputs
- Add corresponding tests

---

## 🔄 Execution Stages

### Stage 1: Prepare Worktree
- Create `.agent/worktrees/selftest-{run_id}/`
- Initialize Git repository
- Create test files from scenario template
- Initial commit

### Stage 2: Baseline Tests
- Run `pytest` in worktree
- Verify all tests pass (sanity check)
- Record baseline coverage

### Stage 3: Plan Generation
- Call `POST /ide/plan` with scenario goal
- LLM generates multi-file change plan
- Persist `plan_id`

### Stage 4: Diff Generation
- Call `POST /ide/diff` with `plan_id`
- Generate unified diffs for each file
- No writes yet (server read-only)

### Stage 5: Apply Diffs
- Call `POST /ide/apply` with worktree path
- SHA-256 verification before patching
- Apply diffs only inside worktree
- Record applied files and rejected hunks

### Stage 6: Run Tests
- Call `POST /run/tests` in worktree
- Verify all tests pass
- Record final coverage
- Block commit/PR if tests fail

### Stage 7: Commit (Optional)
- Git commit changes in worktree
- Record commit SHA

### Stage 8: Open PR (Optional)
- Skipped for self-test (temporary repo)
- Would call `POST /vcs/open-pr` in real scenario

### Stage 9: Complete
- Mark run as successful
- Emit `selftest:end` event

---

## 🔐 Security & Safety

### Sandbox Isolation
- ✅ All writes confined to `.agent/worktrees/selftest-{run_id}/`
- ✅ Main repository **never** touched
- ✅ Temporary Git repo created in worktree

### Policy Enforcement
- ✅ Deny globs apply (even in self-test)
- ✅ Path traversal protection
- ✅ No sensitive path leaks in errors

### Audit Logging
- ✅ Each stage recorded with:
  - `args_hash`
  - `result_hash`
  - `duration_ms`
  - `file_counts`
- ✅ Written to `.agent/audit/audit_YYYYMMDD.jsonl`

### Windows-First
- ✅ Long path support (`\\?\`)
- ✅ UNC path handling
- ✅ File lock retry with exponential backoff

---

## 📡 WebSocket Events

### Reused Events
- `plan:graph` - DAG structure
- `plan:node:start|end|error` - Node execution
- `tests:start|progress|end|failure` - Test execution
- `ide:plan` - Plan generation
- `ide:diff` - Diff generation

### New Events

#### `selftest:start`
```json
{
  "event": "selftest:start",
  "run_id": "abc123",
  "scenario": "hello-cli-fib"
}
```

#### `selftest:end`
```json
{
  "event": "selftest:end",
  "run_id": "abc123",
  "success": true,
  "summary": "Self-test hello-cli-fib completed successfully"
}
```

---

## ✅ Acceptance Criteria

### Orchestration
- ✅ `POST /selftest/run` returns `run_id`
- ✅ `GET /selftest/status` progresses through all stages
- ✅ No human input required
- ✅ Completes autonomously

### Sandbox Safety
- ✅ All writes to `.agent/worktrees/selftest-{run_id}/`
- ✅ Main repo untouched
- ✅ Audit logs prove safety

### Test Execution
- ✅ Tests pass after changes
- ✅ Artifacts and coverage available
- ✅ Failures block commit/PR

### Data Integrity
- ✅ All responses include `source` field
- ✅ Feature flags OFF → 404 with `{degraded:true}`
- ✅ No mock data

### Audit Trail
- ✅ Full stage timeline recorded
- ✅ File SHA checks logged
- ✅ Duration metrics captured

---

## 🚀 Usage

### Enable Features
```bash
# .env
FEATURE_SELFTEST=true
FEATURE_VCS=true
FEATURE_DIFFS=true
FEATURE_TESTS=true
FEATURE_LLM=true

# LLM Configuration
MODEL_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

### Run Self-Test
```bash
# Start self-test
curl -X POST http://localhost:8787/selftest/run \
  -H "Content-Type: application/json" \
  -d '{
    "scenario": "hello-cli-fib",
    "base_branch": "main",
    "options": {
      "commit": true,
      "open_pr": false
    },
    "llm": {
      "enabled": true,
      "provider": "anthropic",
      "model_id": "claude-3-5-sonnet-20241022"
    }
  }'

# Response: {"run_id": "abc123", ...}
```

### Poll Status
```bash
# Check status
curl "http://localhost:8787/selftest/status?run_id=abc123"

# Response shows current stage and artifacts
```

### Cleanup
```bash
# Remove worktree
curl -X DELETE "http://localhost:8787/selftest/cleanup?run_id=abc123"
```

---

## 📊 Expected Timeline

| Stage | Duration | Description |
|-------|----------|-------------|
| Prepare | ~1s | Create worktree, write files |
| Baseline Tests | ~2s | Run initial pytest |
| Plan | ~5-10s | LLM generates plan |
| Diff | ~3-5s | LLM generates diffs |
| Apply | ~1s | Apply patches |
| Tests | ~2s | Run final pytest |
| Commit | ~1s | Git commit |
| **Total** | **~15-22s** | Full pipeline |

---

## 🎯 Files Created

### Services
- `backend/services/selftest.py` - Orchestration service
  - `SelfTestOrchestrator` class
  - Two deterministic scenarios
  - 9-stage execution pipeline
  - State persistence

### Routes
- `backend/api/routes_selftest.py` - API endpoints
  - `POST /selftest/run`
  - `GET /selftest/status`
  - `DELETE /selftest/cleanup`

### Configuration
- `backend/services/config.py` - Added `FEATURE_SELFTEST` flag

### Integration
- `backend/app.py` - Registered `routes_selftest` router

---

## 🧪 Testing the Self-Test

### Manual Test
```bash
# 1. Start server
./scripts/dev_up.sh

# 2. Run self-test
curl -X POST http://localhost:8787/selftest/run \
  -d '{"scenario":"hello-cli-fib","options":{"commit":true}}'

# 3. Poll status until complete
watch -n 2 'curl -s "http://localhost:8787/selftest/status?run_id=abc123" | jq'

# 4. Verify worktree
ls -la .agent/worktrees/selftest-abc123/

# 5. Check audit logs
cat .agent/audit/audit_$(date +%Y%m%d).jsonl | jq 'select(.tool=="selftest")'

# 6. Cleanup
curl -X DELETE "http://localhost:8787/selftest/cleanup?run_id=abc123"
```

### Expected Output
```json
{
  "run_id": "abc123",
  "stage": "complete",
  "success": true,
  "artifacts": {
    "worktree_path": ".agent/worktrees/selftest-abc123",
    "plan_id": "def456",
    "baseline_tests": {
      "passed": 5,
      "failed": 0,
      "coverage": 85.0
    },
    "applied_files": [
      "app/hello.py",
      "tests/test_hello.py"
    ],
    "rejected_hunks": 0,
    "patch_stats": {
      "total_files": 2,
      "applied_files": 2,
      "additions": 25,
      "deletions": 10
    },
    "final_tests": {
      "passed": 8,
      "failed": 0,
      "coverage": 95.0,
      "test_id": "t1a2b3c4"
    },
    "commit_sha": "a1b2c3d4..."
  },
  "degraded": false,
  "source": "system"
}
```

---

## 🎉 Summary

Phase 3.1 adds a **self-test harness** that:

1. ✅ **Creates deterministic test scenarios**
2. ✅ **Orchestrates full pipeline** (9 stages)
3. ✅ **Runs autonomously** (no human input)
4. ✅ **Maintains sandbox isolation** (worktrees only)
5. ✅ **Enforces policy** (deny globs, audit logs)
6. ✅ **Proves the agent works** end-to-end

**The agent can now validate itself!** 🚀

---

## 📚 Documentation

- **API.md**: Add `/selftest/*` endpoints
- **TESTING.md**: Add "Self-Test E2E" section
- **SECURITY.md**: Clarify sandbox writes in self-test
- **CONFIGURATION.md**: Document `FEATURE_SELFTEST`

---

**Phase 3.1 is COMPLETE!** ✅

