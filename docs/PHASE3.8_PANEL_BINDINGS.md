# Phase 3.8 - Panel Bindings Reference

Complete reference for all panel integrations: endpoints, store keys, and WebSocket events.

---

## 1. DashboardPanel

### API Endpoints
- `GET /health` → `{status, version, uptime, features, degraded}`
- `POST /selfcheck/run` → `{id}`
- `GET /selfcheck/status?id=<id>` → `{stage, progress, passed, failed, coverage, degraded}`
- `POST /benchmark/run` → `{run_id, repo_url}`
- `GET /benchmark/status?run_id=<id>` → `{stage, progress, metrics, degraded}`
- `GET /benchmark/report?run_id=<id>` → `{markdown, metrics, degraded}`

### Store Keys
```typescript
dashboard: {
  health?: { status, version, uptime, degraded },
  selfcheck?: { runId, stage, progress, passed, failed, coverage, degraded },
  benchmark?: { runId, status, successRate, durationSec, degraded },
  lastUpdated: number
}
```

### Actions
- `fetchHealth()` - Poll health status
- `startSelfCheck()` - Trigger self-check
- `pollSelfCheck(runId)` - Poll self-check status
- `startBenchmark()` - Trigger benchmark
- `pollBenchmark(runId)` - Poll benchmark status

### WebSocket Events
- `selfcheck:progress` → Update progress
- `selfcheck:complete` → Final results
- `benchmark:update` → Progress update
- `benchmark:complete` → Final metrics

---

## 2. SwarmPanel

### API Endpoints
- `POST /swarm/run` → `{swarm_id, task}`
- `GET /swarm/status?swarm_id=<id>` → `{status, results, degraded}`

### Store Keys
```typescript
swarmState: {
  runId?: string,
  events: SwarmEvent[],
  progress?: number,
  active?: number,
  completed?: number,
  failed?: number,
  degraded?: boolean
}
```

### Actions
- `startSwarm(task)` - Start swarm execution
- `attachSwarm(runId)` - Subscribe to existing swarm
- `resetSwarm()` - Clear swarm state

### WebSocket Events
- `agent:activity` → `{agent, stage, msg, ts, runId}`
- `swarm:update` → `{runId, stage, progress, active, completed, failed}`
- `swarm:complete` → `{runId, results}`

---

## 3. FilesPanel

### API Endpoints
- `POST /files/index-path` body:`{project_root, include, exclude}` → `{task_id}`
- `GET /snippets?path=<path>&start_line=<n>&num_lines=<n>` → `{code: string, path: string}`
- `POST /files/upload-zip` (multipart/form-data) → `{task_id}`
- `GET /index/stats` → `{total_files, total_size, languages}` (optional)

### WebSocket Events
- `tasks:*` → Progress events for indexing/extracting

### Store Keys
```typescript
filesState: {
  list: FileItem[],  // {path, size?, lang?}
  selected?: string,
  code?: string,
  indexing?: { taskId?, progress?, stage?, degraded? },
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `indexPath(root, include?, exclude?)` - Index directory, attaches to WS stream
- `attachTask(taskId)` - Subscribe to task WS events
- `selectFile(path, range?)` - Load file content with optional range
- `uploadZip(file)` - Upload and extract ZIP

---

## 4. PlansPanel

### API Endpoints
- `POST /ide/plan` body:`{goal, project_root}` → `{plan_id, summary, risk_score, files: [{path, impact, rationale}], dag: {nodes, edges}}`
- `GET /ide/plan?plan_id=<id>` → Plan details (if available)

### Store Keys
```typescript
plansState: {
  current?: {
    planId: string,
    summary: string,
    risk: number,
    files: PlanFile[],  // {path, impact: 'low'|'medium'|'high', rationale}
    dag: any
  },
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `createPlan(goal, projectRoot)` - Generate change plan with DAG
- `resetPlans()` - Clear plan state

---

## 5. DiffsPanel

### API Endpoints
- `POST /ide/diff` body:`{plan_id, project_root}` → `{diffs: {[path]: string}}`
- `POST /vcs/prepare` body:`{base_branch, plan_id}` → `{worktree_path, branch}`
- `POST /ide/apply` body:`{plan_id, worktree_path}` → `{applied: [path], rejected: [{path, reason, range?}]}`

### Store Keys
```typescript
diffState: {
  planId?: string,
  diffs: Record<string, string>,
  worktree?: { path: string, branch: string },
  apply?: {
    applied: string[],
    rejected: Array<{path: string, reason: string, range?: [number, number]}>
  },
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `generateDiff(planId, projectRoot)` - Generate unified diffs
- `prepareWorktree(baseBranch, planId)` - Create worktree sandbox
- `applyDiff(planId, worktreePath)` - Apply diffs to worktree
- `resetDiffs()` - Clear diff state

---

## 6. TestsPanel

### API Endpoints
- `POST /run/tests` body:`{worktree_path, framework?}` → `{run_id}`
- `GET /run/status?run_id=<id>` → `{suite?, passed?, failed?, duration?, coverage?, degraded?}`
- `GET /artifacts/<artifact_id>` → `{content, type}`

### WebSocket Events
- `tests:start` → Test run started
- `tests:progress` → Test progress
- `tests:complete` → Final results

### Store Keys
```typescript
testsState: {
  runId?: string,
  suite?: string,
  passed?: number,
  failed?: number,
  durationSec?: number,
  coverage?: number,
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `startTests(worktreePath, framework?)` - Start test run, auto-attaches polling
- `attachTests(runId)` - Poll test status every 2s until complete
- `resetTests()` - Clear test state

---

## 7. DocsPanel

### API Endpoints
- `POST /docs/generate` body:`{project_root, plan_id?}` → `{doc_id}`
- `GET /docs/status?doc_id=<id>` → `{status, filesGenerated?, links?, degraded?}`

### Store Keys
```typescript
docsState: {
  runId?: string,
  files: string[],
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `generateDocs(worktreePath, planId?)` - Generate documentation, auto-attaches polling
- `pollDocs(docId)` - Poll doc status every 2s until complete
- `resetDocs()` - Clear doc state

---

## 8. AuditPanel

### API Endpoints
- `GET /audit/logs` → `{events: [{ts, type, summary, degraded?}], degraded?}`
- `GET /memory/stats` → Stats for audit context (optional)

### WebSocket Events
- `audit:new_entry` → New audit log entry

### Store Keys
```typescript
auditState: {
  events: Array<{ts: number, type: string, summary: string, degraded?: boolean}>,
  loading: boolean,
  error?: string
}
```

### Actions
- `fetchAuditLogs()` - Fetch all audit events
- `resetAudit()` - Clear audit state

---

## 9. ReviewPanel

### API Endpoints
- `POST /review/pr` body:`{worktree_path, base_branch, title, body}` → `{pr_url, degraded?}`
- `GET /review/status?run_id=<id>` → `{summary?, status, degraded?}` (if implemented)

### Store Keys
```typescript
reviewState: {
  prUrl?: string,
  loading: boolean,
  error?: string,
  degraded?: boolean
}
```

### Actions
- `openPR(worktreePath, baseBranch, title, body)` - Create PR
- `resetReview()` - Clear review state

---

## 10. SecurityPanel

### API Endpoints
- `POST /security/scan` body:`{project_root}` → `{scan_id}`
- `GET /security/status?scan_id=<id>` → `{issues: [{id, severity, file, line, msg, fix?}], secrets: [{pattern, file, line, preview}], degraded?}`

### Store Keys
```typescript
securityState: {
  runId?: string,
  issues: Array<{
    id: string,
    severity: 'low'|'medium'|'high'|'critical',
    file: string,
    line: number,
    msg: string,
    fix?: string
  }>,
  secrets: Array<{
    pattern: string,
    file: string,
    line: number,
    preview: string
  }>,
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `scanSecurity(worktreePath)` - Start security scan, auto-attaches polling
- `pollSecurity(scanId)` - Poll scan status every 2s until complete
- `resetSecurity()` - Clear security state

---

## 11. HealPanel

### API Endpoints
- `POST /heal/run` body:`{project_root}` → `{heal_id}`
- `GET /heal/status?heal_id=<id>` → `{issues: [{id, desc, file, line}], proposals: [{goal, rationale}], degraded?}`

### Store Keys
```typescript
healState: {
  runId?: string,
  issues: Array<{
    id: string,
    desc: string,
    file: string,
    line: number
  }>,
  proposals: Array<{
    goal: string,
    rationale: string
  }>,
  degraded?: boolean,
  loading: boolean,
  error?: string
}
```

### Actions
- `runHeal(worktreePath)` - Start healing process, auto-attaches polling
- `pollHeal(healId)` - Poll heal status every 2s until proposals ready
- `toPlanFromHeal(proposalIndex)` - Route to PlansPanel with proposal.goal prefilled
- `resetHeal()` - Clear heal state

---

## 12. MemoryPanel

### API Endpoints
- `POST /memory/store` → `{memory_id, scope, content_type}`
- `POST /memory/search` → `{query, results, count}`
- `GET /memory/stats?scope=<scope>` → `{count, vectors, dimension}`

### Store Keys
```typescript
memoryState: {
  stats?: { count: number, vectors: number },
  results: any[],
  degraded?: boolean
}
```

### Actions
- `searchMemory(q)` - Search vector memory
- `storeMemory(item)` - Store item in memory
- `fetchMemoryStats()` - Get memory statistics

---

## Common Patterns

### Error Handling
```typescript
try {
  const result = await api.myEndpoint();
  if (result.degraded) {
    set({ myState: { ...state, degraded: true } });
    // Show yellow banner in UI
  } else {
    set({ myState: { ...state, data: result, degraded: false } });
  }
} catch (error) {
  console.error('API error:', error);
  set({ myState: { ...state, degraded: true } });
}
```

### WebSocket Subscription
```typescript
const { isConnected, sendMessage } = useWebSocket({
  url: 'ws://localhost:8000/...',
  onMessage: (msg) => {
    // Auto-routed to store
  },
});
```

### Polling Pattern
```typescript
useEffect(() => {
  if (!runId) return;
  
  const interval = setInterval(async () => {
    const status = await api.getStatus(runId);
    store.updateStatus(status);
    
    if (status.complete) {
      clearInterval(interval);
    }
  }, 2000);
  
  return () => clearInterval(interval);
}, [runId]);
```

---

## Degraded State Handling

### UI Banner Component
```typescript
{degraded && (
  <div className="bg-yellow-100 border-l-4 border-yellow-500 p-4">
    <p className="text-yellow-700">
      ⚠️ Feature partially available - some data may be unavailable
    </p>
  </div>
)}
```

### Store Pattern
```typescript
interface MyState {
  data?: any;
  degraded?: boolean;
  error?: string;
}
```

---

## Testing Checklist

### Per Panel
- [ ] API calls work
- [ ] WebSocket events received
- [ ] Store updates correctly
- [ ] UI reflects state
- [ ] Degraded state shows banner
- [ ] Error handling works
- [ ] Loading states display
- [ ] Actions trigger correctly

### Integration
- [ ] Panel-to-panel navigation works
- [ ] Data flows between panels
- [ ] WebSocket reconnect works
- [ ] Polling resumes after disconnect
- [ ] All degraded states handled

---

## Quick Reference

### Start Backend
```bash
export FEATURE_LLM=true
export FEATURE_CONFIDENCE=true
export FEATURE_QUICK=true
export FEATURE_BENCHMARK=true
export FEATURE_SELFCHECK=true
export FEATURE_SWARM=true
export FEATURE_REVIEW=true
export FEATURE_DOCS=true
export FEATURE_SECURITY=true
export FEATURE_HEAL=true
export FEATURE_MEMORY_V2=true

python -m backend.main
```

### Start Frontend
```bash
cd frontend-react
npm run dev
```

### Test Flow
1. Dashboard: Health → Self-Check → Benchmark
2. Chat: Send message → See streaming
3. Swarm: Start task → Watch agents
4. Files: Index → Select → View code
5. Plans: Create → View DAG
6. Diffs: Generate → Apply
7. Tests: Run → View results
8. Memory: Search → Store → Stats

---

**Status**: Reference Complete  
**Last Updated**: Phase 3.8 Implementation

