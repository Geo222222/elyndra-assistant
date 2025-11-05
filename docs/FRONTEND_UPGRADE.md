# Frontend Upgrade: Phase 3 Features

**Current Status**: Phase 1 UI (Chat, File Upload, Memory)  
**Goal**: Add UI for Phase 3 features (Plans, Diffs, Worktrees, Self-Tests)

---

## 🎯 What's Missing

The current frontend (`frontend/index.html`, `frontend/app.js`) only supports:
- ✅ Chat with WebSocket streaming
- ✅ File upload (ZIP)
- ✅ Path indexing
- ✅ Code snippets
- ✅ Memory management

**Missing Phase 3 Features**:
- ❌ Change plans viewer
- ❌ Diff preview with syntax highlighting
- ❌ Worktree management
- ❌ Self-test execution & monitoring
- ❌ Test results streaming
- ❌ Benchmark reports
- ❌ Audit log viewer
- ❌ Feature flag toggles

---

## 📋 Quick Fix: Add Phase 3 Panels

### Option 1: Extend Existing Frontend (Minimal)

Add new panels to `frontend/index.html`:

```html
<!-- Plans Panel -->
<div class="panel plans-panel">
    <div class="panel-header">
        <h2>📋 Change Plans</h2>
        <button id="createPlan" class="btn-primary">New Plan</button>
    </div>
    <div class="panel-body">
        <div id="plansList" class="plans-list"></div>
    </div>
</div>

<!-- Diffs Panel -->
<div class="panel diffs-panel">
    <div class="panel-header">
        <h2>📝 Diffs</h2>
    </div>
    <div class="panel-body">
        <div id="diffViewer" class="diff-viewer"></div>
    </div>
</div>

<!-- Worktrees Panel -->
<div class="panel worktrees-panel">
    <div class="panel-header">
        <h2>🌳 Worktrees</h2>
        <button id="refreshWorktrees" class="btn-secondary">Refresh</button>
    </div>
    <div class="panel-body">
        <div id="worktreesList" class="worktrees-list"></div>
    </div>
</div>

<!-- Self-Test Panel -->
<div class="panel selftest-panel">
    <div class="panel-header">
        <h2>🧪 Self-Test</h2>
        <button id="runSelfTest" class="btn-primary">Run Test</button>
    </div>
    <div class="panel-body">
        <div id="selftestStatus" class="selftest-status"></div>
    </div>
</div>
```

Add JavaScript to `frontend/app.js`:

```javascript
// Plans Management
async createPlan() {
    const goal = prompt('Enter goal:');
    if (!goal) return;
    
    const response = await fetch('/ide/plan', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            goal,
            project_root: this.projectRoot,
        }),
    });
    
    const plan = await response.json();
    this.displayPlan(plan);
}

displayPlan(plan) {
    const plansEl = document.getElementById('plansList');
    const planEl = document.createElement('div');
    planEl.className = 'plan-item';
    planEl.innerHTML = `
        <div class="plan-header">
            <h3>${plan.summary}</h3>
            <span class="risk-badge risk-${this.getRiskLevel(plan.risk_score)}">
                Risk: ${(plan.risk_score * 100).toFixed(0)}%
            </span>
        </div>
        <div class="plan-files">
            ${plan.files.map(f => `
                <div class="plan-file">
                    <span class="file-path">${f.path}</span>
                    <span class="file-impact">${f.impact}</span>
                </div>
            `).join('')}
        </div>
        <div class="plan-actions">
            <button onclick="app.generateDiff('${plan.plan_id}')">Generate Diff</button>
        </div>
    `;
    plansEl.appendChild(planEl);
}

// Diff Viewer
async generateDiff(planId) {
    const response = await fetch('/ide/diff', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            plan_id: planId,
            project_root: this.projectRoot,
        }),
    });
    
    const { diffs } = await response.json();
    this.displayDiffs(diffs);
}

displayDiffs(diffs) {
    const diffEl = document.getElementById('diffViewer');
    diffEl.innerHTML = '';
    
    Object.entries(diffs).forEach(([file, diff]) => {
        const fileEl = document.createElement('div');
        fileEl.className = 'diff-file';
        fileEl.innerHTML = `
            <div class="diff-file-header">${file}</div>
            <pre class="diff-content">${this.escapeHtml(diff)}</pre>
        `;
        diffEl.appendChild(fileEl);
    });
}

// Self-Test
async runSelfTest() {
    const scenario = prompt('Scenario (hello-cli-fib or wordcount-cli):', 'hello-cli-fib');
    if (!scenario) return;
    
    const response = await fetch('/selftest/run', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            scenario,
            base_branch: 'main',
            options: { commit: true, open_pr: false },
            llm: { enabled: true, provider: 'anthropic' },
        }),
    });
    
    const { run_id } = await response.json();
    this.pollSelfTestStatus(run_id);
}

async pollSelfTestStatus(runId) {
    const statusEl = document.getElementById('selftestStatus');
    
    const interval = setInterval(async () => {
        const response = await fetch(`/selftest/status?run_id=${runId}`);
        const status = await response.json();
        
        statusEl.innerHTML = `
            <div class="selftest-stage">Stage: ${status.stage}</div>
            <div class="selftest-artifacts">
                <pre>${JSON.stringify(status.artifacts, null, 2)}</pre>
            </div>
        `;
        
        if (status.stage === 'complete' || status.stage === 'failed') {
            clearInterval(interval);
        }
    }, 2000);
}
```

**Pros**: Quick, minimal changes  
**Cons**: Cluttered UI, no syntax highlighting, basic styling

---

### Option 2: Modern React Dashboard (Recommended)

Create a new React-based dashboard in `frontend-v2/`:

```
frontend-v2/
├── src/
│   ├── components/
│   │   ├── Chat.tsx
│   │   ├── Plans.tsx
│   │   ├── DiffViewer.tsx
│   │   ├── Worktrees.tsx
│   │   ├── SelfTest.tsx
│   │   ├── Benchmarks.tsx
│   │   └── AuditLogs.tsx
│   ├── hooks/
│   │   ├── useWebSocket.ts
│   │   └── useAPI.ts
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── vite.config.ts
```

**Tech Stack**:
- React 18 + TypeScript
- TailwindCSS (styling)
- Monaco Editor (code/diff viewer)
- Chart.js (metrics)
- WebSocket client

**Features**:
- ✅ Tabbed interface
- ✅ Syntax-highlighted diffs
- ✅ Real-time WebSocket updates
- ✅ Responsive design
- ✅ Dark mode
- ✅ Search/filter

**Pros**: Modern, professional, scalable  
**Cons**: More work (~2-3 weeks)

---

## 🚀 Recommended Approach

### Phase 1: Quick Enhancements (1-2 days)

**Add to existing frontend**:
1. Plans panel with basic display
2. Diff viewer (plain text, no highlighting)
3. Self-test status display
4. Feature flag toggles in header

**Files to modify**:
- `frontend/index.html` - Add new panels
- `frontend/app.js` - Add API calls
- `frontend/styles.css` - Add basic styles

### Phase 2: React Dashboard (2-3 weeks)

**Build new frontend**:
1. Setup React + Vite + TypeScript
2. Implement all Phase 3 features
3. Add Monaco Editor for diffs
4. Add Chart.js for metrics
5. Deploy alongside existing frontend

**Route split**:
- `/` - Legacy frontend (Phase 1)
- `/v2/` - New React dashboard (Phase 3)

---

## 📝 Implementation: Quick Enhancements

### 1. Add Plans Panel

**HTML** (`frontend/index.html`):
```html
<!-- Add after Memory Panel -->
<div class="panel plans-panel">
    <div class="panel-header">
        <h2>📋 Plans</h2>
        <div class="plan-controls">
            <input type="text" id="planGoal" placeholder="Enter goal...">
            <button id="createPlan" class="btn-primary">Create Plan</button>
        </div>
    </div>
    <div class="panel-body">
        <div id="plansList" class="plans-list">
            <p class="placeholder">No plans yet. Create one to get started.</p>
        </div>
    </div>
</div>
```

**JavaScript** (`frontend/app.js`):
```javascript
// Add to setupEventListeners()
document.getElementById('createPlan').addEventListener('click', () => this.createPlan());

// Add method
async createPlan() {
    const goal = document.getElementById('planGoal').value.trim();
    if (!goal) {
        alert('Please enter a goal');
        return;
    }
    
    if (!this.projectRoot) {
        alert('Please set project root first');
        return;
    }
    
    try {
        const response = await fetch('/ide/plan', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                goal,
                project_root: this.projectRoot,
                constraints: {},
            }),
        });
        
        const plan = await response.json();
        
        if (response.ok) {
            this.displayPlan(plan);
            document.getElementById('planGoal').value = '';
        } else {
            alert(`Plan generation failed: ${plan.error}`);
        }
    } catch (error) {
        console.error('Plan error:', error);
        alert(`Plan generation failed: ${error.message}`);
    }
}

displayPlan(plan) {
    const plansEl = document.getElementById('plansList');
    
    // Remove placeholder
    const placeholder = plansEl.querySelector('.placeholder');
    if (placeholder) {
        placeholder.remove();
    }
    
    const planEl = document.createElement('div');
    planEl.className = 'plan-item';
    planEl.innerHTML = `
        <div class="plan-header">
            <h3>${this.escapeHtml(plan.summary)}</h3>
            <span class="risk-badge ${this.getRiskClass(plan.risk_score)}">
                Risk: ${(plan.risk_score * 100).toFixed(0)}%
            </span>
        </div>
        <div class="plan-meta">
            <span>Files: ${plan.files.length}</span>
            <span>Model: ${plan.model}</span>
        </div>
        <div class="plan-files">
            ${plan.files.map(f => `
                <div class="plan-file">
                    <span class="file-path">${this.escapeHtml(f.path)}</span>
                    <span class="file-impact impact-${f.impact}">${f.impact}</span>
                </div>
            `).join('')}
        </div>
        <div class="plan-actions">
            <button class="btn-primary" onclick="app.generateDiff('${plan.plan_id}')">
                Generate Diff
            </button>
        </div>
    `;
    
    plansEl.appendChild(planEl);
}

getRiskClass(score) {
    if (score < 0.3) return 'risk-low';
    if (score < 0.7) return 'risk-medium';
    return 'risk-high';
}
```

**CSS** (`frontend/styles.css`):
```css
.plans-panel {
    grid-column: span 2;
}

.plan-controls {
    display: flex;
    gap: 8px;
}

.plan-controls input {
    flex: 1;
    padding: 8px;
    border: 1px solid #444;
    border-radius: 4px;
    background: #1a1a2e;
    color: #e0e0e0;
}

.plan-item {
    background: #1a1a2e;
    border: 1px solid #444;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
}

.plan-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
}

.plan-header h3 {
    margin: 0;
    font-size: 16px;
}

.risk-badge {
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: 600;
}

.risk-low {
    background: #2ecc71;
    color: #fff;
}

.risk-medium {
    background: #f39c12;
    color: #fff;
}

.risk-high {
    background: #e74c3c;
    color: #fff;
}

.plan-files {
    margin: 12px 0;
}

.plan-file {
    display: flex;
    justify-content: space-between;
    padding: 8px;
    background: #0f0f23;
    border-radius: 4px;
    margin-bottom: 4px;
}

.file-impact {
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 11px;
}

.impact-low {
    background: #27ae60;
    color: #fff;
}

.impact-medium {
    background: #e67e22;
    color: #fff;
}

.impact-high {
    background: #c0392b;
    color: #fff;
}

.plan-actions {
    margin-top: 12px;
    display: flex;
    gap: 8px;
}
```

### 2. Add Diff Viewer

Similar pattern for diffs, self-tests, etc.

---

## ✅ Acceptance Criteria

### Quick Enhancements
- ✅ Plans panel displays generated plans
- ✅ Diff viewer shows unified diffs
- ✅ Self-test status updates in real-time
- ✅ Feature flags toggleable in UI
- ✅ All Phase 3 endpoints accessible

### React Dashboard (Future)
- ✅ Modern, responsive design
- ✅ Syntax-highlighted code/diffs
- ✅ Real-time WebSocket updates
- ✅ Search and filtering
- ✅ Dark mode support

---

## 🎯 Recommendation

**Start with Quick Enhancements** (1-2 days):
1. Add Plans panel
2. Add basic Diff viewer
3. Add Self-Test status
4. Test end-to-end

**Then build React Dashboard** (Phase 3.3):
- Professional UI
- Full feature parity
- Better UX

**This gives you working UI now, with a path to excellence later.** ✅

