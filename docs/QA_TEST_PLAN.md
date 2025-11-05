# QA Test Plan: Complete Panel Testing

**Date**: 2025-01-11  
**QA Engineer**: AI Assistant  
**Status**: Backend NOT RUNNING - Manual Testing Required Once Backend is Started

## System Status

- ✅ Frontend: Running on port 3000
- ❌ Backend: NOT RUNNING on port 8787
- ⚠️ **Action Required**: Start backend before testing

---

## Panel 1: Dashboard Panel

### Components to Test
1. **Fitness Widget** (`FitnessWidget.tsx`)
   - Overall score badge (green/yellow/red)
   - 5 horizontal bars (Tests 50%, Bench 20%, Confidence 20%, Files 5%, Security 5%)
   - Hard gates failed pills
   - History sparkline

2. **DAG Timeline** (`DagTimeline.tsx`)
   - Expandable nodes
   - Status indicators (queued/running/success/fail)
   - Stdout/stderr tail (last 80 lines)
   - Key metrics (fitness, files changed, test pass %)
   - "Open Evidence" link

3. **Status Cards**
   - Self-Check status
   - Active Agents
   - Benchmarks
   - Execution Status

### API Endpoints Called
- `GET /health` - Health check
- `GET /api/config` - Feature flags
- `GET /selfcheck/evidence` - Fitness summary
- `GET /autotask/dag?execution_id={id}` - DAG timeline
- `GET /autotask/status?execution_id={id}` - Auto-task status
- `POST /autotask/start` - Start auto-task
- `POST /autotask/confirm` - Confirm auto-task

### Buttons/Inputs to Test
1. **Goal Input** (textarea)
   - ✅ Verify text input works
   - ✅ Verify placeholder text displays
   - ⚠️ **Test**: Input validation (min length, required)

2. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Path validation, localStorage persistence

3. **EA Mode Toggle** (checkbox)
   - ✅ Verify toggle works
   - ⚠️ **Test**: EA parameters visibility (K, Max Files, Max Hunks, Min Confidence)

4. **Start Auto-Task Button**
   - ⚠️ **Test**: Button disabled when goal/projectRoot empty
   - ⚠️ **Test**: Button calls `startAutoTask()` with correct parameters
   - ⚠️ **Test**: DAG timeline appears after start
   - ⚠️ **Test**: WebSocket events update timeline

5. **Confirm/Cancel Buttons** (when confirmation required)
   - ⚠️ **Test**: Buttons appear when `requiresConfirmation` is true
   - ⚠️ **Test**: Continue calls `confirmAutoTask(executionId, true)`
   - ⚠️ **Test**: Cancel calls `confirmAutoTask(executionId, false)`

### WebSocket Events to Test
- `autotask:stage` - Stage updates
- `autotask:node:start` - Node started
- `autotask:node:end` - Node completed
- `autotask:progress` - Progress updates
- `autotask:summary` - Execution complete
- `tool_start` - Tool execution started
- `tool_end` - Tool execution ended

### Issues Found
- ⚠️ **Backend not running** - Cannot test API calls
- ⚠️ **Need to verify**: DAG polling stops on terminal state
- ⚠️ **Need to verify**: Fitness summary updates after autonomy cycle

---

## Panel 2: Chat Panel

### Components to Test
1. **Message List**
   - Message rendering (user/assistant/system)
   - Confidence indicators
   - Reasoning/sources display
   - Timestamp formatting

2. **Input Area**
   - Text input
   - Send button
   - Connection status indicator

3. **WebSocket Connection**
   - Chat WebSocket: `ws://localhost:8787/api/chat/stream?session_id={id}`
   - Main WebSocket: `ws://localhost:8787/ws`

### API Endpoints Called
- `POST /api/chat/stream` - Send message (via WebSocket)
- `GET /api/chat/sessions` - List chat sessions
- `GET /api/chat/history?session_id={id}` - Get chat history

### Buttons/Inputs to Test
1. **Message Input** (textarea)
   - ✅ Verify text input works
   - ✅ Verify Enter sends, Shift+Enter newline
   - ⚠️ **Test**: Input disabled when WebSocket disconnected
   - ⚠️ **Test**: Message sent via WebSocket when connected

2. **Send Button**
   - ⚠️ **Test**: Button disabled when input empty or disconnected
   - ⚠️ **Test**: Button sends message via WebSocket
   - ⚠️ **Test**: Message appears in chat after sending

3. **Clear Messages** (if exists)
   - ⚠️ **Test**: Clears message history

4. **History/Sessions** (if exists)
   - ⚠️ **Test**: Loads previous sessions
   - ⚠️ **Test**: Switches between sessions

### WebSocket Events to Test
- `token` - Streaming token (appends to buffer)
- `final` - Final message (adds to messages)
- `error` - Error message
- `tool_start` - Tool execution started
- `tool_end` - Tool execution ended

### Issues Found
- ⚠️ **Backend not running** - Cannot test WebSocket connection
- ⚠️ **Need to verify**: Message streaming works correctly
- ⚠️ **Need to verify**: Connection status updates correctly

---

## Panel 3: Files Panel

### Components to Test
1. **Directory Browser**
   - File tree navigation
   - File selection
   - File content display (Monaco Editor)

2. **File Operations**
   - Upload files
   - Index project
   - Search files

### API Endpoints Called
- `GET /api/files/list?path={path}` - List files
- `GET /api/files/read?path={path}` - Read file content
- `POST /api/files/upload` - Upload file
- `POST /api/files/index?path={path}` - Index project
- `GET /api/files/search?query={query}` - Search files

### Buttons/Inputs to Test
1. **Project Root Input** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Auto-index on project root change

2. **Index Button** (if exists)
   - ⚠️ **Test**: Calls `indexPath()` with correct path
   - ⚠️ **Test**: Shows loading state during indexing
   - ⚠️ **Test**: Updates file list after indexing

3. **Upload Button** (if exists)
   - ⚠️ **Test**: File picker opens
   - ⚠️ **Test**: Uploads file to backend
   - ⚠️ **Test**: File appears in file list after upload

4. **Search Input** (if exists)
   - ⚠️ **Test**: Searches files
   - ⚠️ **Test**: Displays search results

### WebSocket Events to Test
- `index:started` - Indexing started
- `index:progress` - Indexing progress
- `index:complete` - Indexing complete
- `task:progress` - Task progress
- `task:complete` - Task complete

### Issues Found
- ⚠️ **Backend not running** - Cannot test file operations
- ⚠️ **Need to verify**: Auto-indexing works correctly

---

## Panel 4: Plans Panel

### Components to Test
1. **Plan Creation Form**
   - Goal input
   - Project root selection
   - Context budget
   - Context snippets

2. **Context Search**
   - Search query input
   - Search results display
   - Add snippet to context

3. **Plan Display**
   - Plan details
   - File plans
   - Actions

### API Endpoints Called
- `POST /api/plans/create` - Create plan
- `GET /api/plans/{plan_id}` - Get plan
- `POST /api/plans/search-context` - Search context
- `GET /api/plans/{plan_id}/status` - Get plan status

### Buttons/Inputs to Test
1. **Goal Input** (textarea)
   - ✅ Verify text input works
   - ⚠️ **Test**: Input required for plan creation

2. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for plan creation

3. **Context Budget** (number input)
   - ✅ Verify number input works
   - ⚠️ **Test**: Validation (min/max values)

4. **Search Context Button**
   - ⚠️ **Test**: Calls `api.plans.searchContext()` with query
   - ⚠️ **Test**: Displays search results
   - ⚠️ **Test**: Shows loading state

5. **Add Snippet Button**
   - ⚠️ **Test**: Adds snippet to context list
   - ⚠️ **Test**: Updates token estimate

6. **Create Plan Button**
   - ⚠️ **Test**: Button disabled when goal/projectRoot empty
   - ⚠️ **Test**: Calls `createPlan()` with correct parameters
   - ⚠️ **Test**: Shows loading state
   - ⚠️ **Test**: Plan appears after creation

### Issues Found
- ⚠️ **Backend not running** - Cannot test plan creation
- ⚠️ **Need to verify**: Context search works correctly
- ⚠️ **Need to verify**: Token estimation is accurate

---

## Panel 5: Diffs Panel

### Components to Test
1. **Diff Display**
   - Unified diff view (Monaco DiffEditor)
   - Original vs Modified code
   - Hunks/highlights

2. **Worktree Management**
   - Base branch selection
   - Worktree path display
   - Apply diff button

### API Endpoints Called
- `POST /api/diffs/generate?plan_id={id}` - Generate diff
- `POST /api/diffs/prepare-worktree` - Prepare worktree
- `POST /api/diffs/apply?plan_id={id}` - Apply diff
- `GET /api/diffs/{diff_id}` - Get diff

### Buttons/Inputs to Test
1. **Base Branch Input** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Default value is "main"

2. **Generate Diff Button**
   - ⚠️ **Test**: Button disabled when no plan selected
   - ⚠️ **Test**: Calls `generateDiff()` with plan_id
   - ⚠️ **Test**: Diff displays after generation

3. **Prepare Worktree Button**
   - ⚠️ **Test**: Button disabled when no plan/diff
   - ⚠️ **Test**: Calls `prepareWorktree()` with base branch
   - ⚠️ **Test**: Worktree path displayed after preparation

4. **Apply Diff Button**
   - ⚠️ **Test**: Button disabled when no worktree
   - ⚠️ **Test**: Calls `applyDiff()` with plan_id and worktree path
   - ⚠️ **Test**: Shows success/error message

### Issues Found
- ⚠️ **Backend not running** - Cannot test diff operations
- ⚠️ **Need to verify**: Diff generation works correctly
- ⚠️ **Need to verify**: Worktree preparation works correctly

---

## Panel 6: Tests Panel

### Components to Test
1. **Test Execution**
   - Test runner controls
   - Test results display
   - Coverage metrics

2. **Test History**
   - Previous test runs
   - Test results summary

### API Endpoints Called
- `POST /api/tests/run?path={path}` - Run tests
- `GET /api/tests/status?run_id={id}` - Get test status
- `GET /api/tests/results?run_id={id}` - Get test results
- `GET /api/tests/coverage?path={path}` - Get coverage

### Buttons/Inputs to Test
1. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for test execution

2. **Run Tests Button**
   - ⚠️ **Test**: Button disabled when no project root
   - ⚠️ **Test**: Calls test runner API
   - ⚠️ **Test**: Shows test results after execution

3. **Test Filter/Search** (if exists)
   - ⚠️ **Test**: Filters test results
   - ⚠️ **Test**: Searches test names

### Issues Found
- ⚠️ **Backend not running** - Cannot test test execution
- ⚠️ **Need to verify**: Test results display correctly
- ⚠️ **Need to verify**: Coverage metrics are accurate

---

## Panel 7: Docs Panel

### Components to Test
1. **Documentation Generation**
   - Doc type selection
   - Generation controls
   - Generated docs display

2. **Doc Preview**
   - Markdown rendering
   - Code highlighting

### API Endpoints Called
- `POST /api/docs/generate` - Generate docs
- `GET /api/docs/{doc_id}` - Get doc
- `GET /api/docs/{doc_id}/status` - Get doc status

### Buttons/Inputs to Test
1. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for doc generation

2. **Doc Type Selection** (if exists)
   - ⚠️ **Test**: Multiple doc types selectable
   - ⚠️ **Test**: Selection affects generation

3. **Generate Docs Button**
   - ⚠️ **Test**: Button disabled when no project root
   - ⚠️ **Test**: Calls doc generation API
   - ⚠️ **Test**: Shows generated docs after completion

### Issues Found
- ⚠️ **Backend not running** - Cannot test doc generation
- ⚠️ **Need to verify**: Doc generation works correctly

---

## Panel 8: Audit Panel

### Components to Test
1. **Audit Execution**
   - Audit controls
   - Audit results display
   - Issues list

### API Endpoints Called
- `POST /api/audit/run?path={path}` - Run audit
- `GET /api/audit/{audit_id}` - Get audit results
- `GET /api/audit/{audit_id}/status` - Get audit status

### Buttons/Inputs to Test
1. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for audit

2. **Run Audit Button**
   - ⚠️ **Test**: Button disabled when no project root
   - ⚠️ **Test**: Calls audit API
   - ⚠️ **Test**: Shows audit results after completion

### Issues Found
- ⚠️ **Backend not running** - Cannot test audit operations

---

## Panel 9: Review Panel

### Components to Test
1. **PR Creation Form**
   - Title input
   - Body textarea
   - Base branch selection
   - Worktree path

2. **PR Preview**
   - PR details
   - File changes summary

### API Endpoints Called
- `POST /api/review/open-pr` - Create PR
- `GET /api/review/{pr_id}` - Get PR details

### Buttons/Inputs to Test
1. **Worktree Path** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for PR creation

2. **Base Branch** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Default value is "main"

3. **Title Input** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for PR creation

4. **Body Textarea**
   - ✅ Verify text input works
   - ⚠️ **Test**: Optional field

5. **Open PR Button**
   - ⚠️ **Test**: Button disabled when title/worktree empty
   - ⚠️ **Test**: Calls `openPR()` with correct parameters
   - ⚠️ **Test**: Shows PR URL after creation

### Issues Found
- ⚠️ **Backend not running** - Cannot test PR creation

---

## Panel 10: Security Panel

### Components to Test
1. **Security Scan**
   - Scan controls
   - Scan results display
   - Security issues list

### API Endpoints Called
- `POST /api/security/scan?path={path}` - Run security scan
- `GET /api/security/{scan_id}` - Get scan results
- `GET /api/security/{scan_id}/status` - Get scan status

### Buttons/Inputs to Test
1. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for security scan

2. **Scan Type Selection** (if exists)
   - ⚠️ **Test**: Multiple scan types selectable

3. **Run Scan Button**
   - ⚠️ **Test**: Button disabled when no project root
   - ⚠️ **Test**: Calls security scan API
   - ⚠️ **Test**: Shows scan results after completion

### Issues Found
- ⚠️ **Backend not running** - Cannot test security scanning

---

## Panel 11: Heal Panel

### Components to Test
1. **Healing Execution**
   - Healing controls
   - Healing proposals
   - Healing results

### API Endpoints Called
- `POST /api/heal/run?path={path}` - Run healing
- `GET /api/heal/{heal_id}` - Get healing results
- `GET /api/heal/{heal_id}/status` - Get healing status

### Buttons/Inputs to Test
1. **Worktree Path** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for healing

2. **Run Heal Button**
   - ⚠️ **Test**: Button disabled when no worktree path
   - ⚠️ **Test**: Calls `runHeal()` with worktree path
   - ⚠️ **Test**: Shows healing proposals after completion

3. **Create Plan from Proposal** (if exists)
   - ⚠️ **Test**: Button creates plan from healing proposal
   - ⚠️ **Test**: Switches to Plans panel

### Issues Found
- ⚠️ **Backend not running** - Cannot test healing operations

---

## Panel 12: Swarm Panel

### Components to Test
1. **Swarm Execution**
   - Swarm controls
   - Agent status
   - Swarm results

### API Endpoints Called
- `POST /api/swarm/execute` - Execute swarm
- `GET /api/swarm/{swarm_id}` - Get swarm results
- `GET /api/swarm/{swarm_id}/status` - Get swarm status

### Buttons/Inputs to Test
1. **Goal Input** (textarea)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for swarm execution

2. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for swarm execution

3. **Execute Swarm Button**
   - ⚠️ **Test**: Button disabled when goal/projectRoot empty
   - ⚠️ **Test**: Calls swarm execution API
   - ⚠️ **Test**: Shows agent status during execution

### Issues Found
- ⚠️ **Backend not running** - Cannot test swarm operations

---

## Panel 13: Memory Panel

### Components to Test
1. **Memory Search**
   - Search input
   - Search results
   - Memory entry display

2. **Memory Storage**
   - Content input
   - Kind selection
   - Store button

### API Endpoints Called
- `POST /api/memory/search` - Search memory
- `POST /api/memory/store` - Store memory
- `GET /api/memory/stats` - Get memory stats

### Buttons/Inputs to Test
1. **Search Query** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Calls `searchMemory()` with query
   - ⚠️ **Test**: Displays search results

2. **Content Input** (textarea)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for storing memory

3. **Kind Selection** (select)
   - ✅ Verify selection works
   - ⚠️ **Test**: Options: note, fact, plan, diff, test

4. **Store Button**
   - ⚠️ **Test**: Button disabled when content empty
   - ⚠️ **Test**: Calls `storeMemory()` with content and kind
   - ⚠️ **Test**: Updates memory stats after storing

### Issues Found
- ⚠️ **Backend not running** - Cannot test memory operations
- ⚠️ **Need to verify**: Memory search works correctly
- ⚠️ **Need to verify**: Memory stats update correctly

---

## Panel 14: EA Panel

### Components to Test
1. **EA Configuration**
   - Population size
   - Generations
   - Mutation rate
   - Crossover rate
   - Weights configuration

2. **EA Execution**
   - Start/Stop controls
   - Generation progress
   - Candidate display
   - Fitness history

### API Endpoints Called
- `POST /api/ea/start` - Start EA run
- `GET /api/ea/status?run_id={id}` - Get EA status
- `POST /api/ea/stop` - Stop EA run
- `POST /api/ea/promote` - Promote candidate

### Buttons/Inputs to Test
1. **Goal Input** (textarea)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required for EA run

2. **Project Root** (DirectoryBrowser)
   - ✅ Verify directory selection works
   - ⚠️ **Test**: Required for EA run

3. **Population Size** (number input)
   - ✅ Verify number input works
   - ⚠️ **Test**: Validation (min/max values)

4. **Generations** (number input)
   - ✅ Verify number input works
   - ⚠️ **Test**: Validation (min/max values)

5. **Mutation Rate** (number input)
   - ✅ Verify number input works
   - ⚠️ **Test**: Validation (0.0-1.0 range)

6. **Crossover Rate** (number input)
   - ✅ Verify number input works
   - ⚠️ **Test**: Validation (0.0-1.0 range)

7. **Weights** (number inputs)
   - ✅ Verify number inputs work
   - ⚠️ **Test**: Validation (0.0-1.0 range)

8. **Start EA Run Button**
   - ⚠️ **Test**: Button disabled when goal/projectRoot empty or running
   - ⚠️ **Test**: Calls `startEARun()` with correct parameters
   - ⚠️ **Test**: Shows generation progress

9. **Stop Button**
   - ⚠️ **Test**: Button disabled when not running
   - ⚠️ **Test**: Calls `stopEARun()` with run_id
   - ⚠️ **Test**: Stops EA execution

10. **Promote Best Button**
    - ⚠️ **Test**: Button appears when run complete and best candidate exists
    - ⚠️ **Test**: Calls `promoteCandidate()` with candidate_id
    - ⚠️ **Test**: Creates PR for promoted candidate

### Issues Found
- ⚠️ **Backend not running** - Cannot test EA operations
- ⚠️ **Need to verify**: EA execution works correctly
- ⚠️ **Need to verify**: Fitness calculation is accurate

---

## Panel 15: Improver Panel

### Components to Test
1. **Improvement Dashboard**
   - Dashboard stats
   - Champion/Challenger list
   - Approval queue

2. **Improvement Cycle**
   - Start cycle controls
   - Cycle progress
   - Improvement results

### API Endpoints Called
- `POST /api/improver/start-cycle` - Start improvement cycle
- `GET /api/improver/dashboard` - Get dashboard
- `GET /api/improver/champions` - List champions
- `GET /api/improver/challengers` - List challengers
- `GET /api/improver/approvals` - List approvals
- `POST /api/improver/approve` - Approve improvement

### Buttons/Inputs to Test
1. **Tool Selection** (select)
   - ✅ Verify selection works
   - ⚠️ **Test**: Options: tools from champion list

2. **Mode Selection** (radio/select)
   - ✅ Verify selection works
   - ⚠️ **Test**: Options: champion_challenger, map_elites

3. **Start Cycle Button**
   - ⚠️ **Test**: Button calls `startCycle()` with tool and mode
   - ⚠️ **Test**: Shows cycle progress

4. **Approve Button**
   - ⚠️ **Test**: Button calls `approveImprovement()` with tool_name
   - ⚠️ **Test**: Updates approval list after approval

5. **Refresh Dashboard Button**
   - ⚠️ **Test**: Button calls `getDashboard()`
   - ⚠️ **Test**: Updates dashboard stats

### Issues Found
- ⚠️ **Backend not running** - Cannot test improver operations
- ⚠️ **Need to verify**: Improvement cycle works correctly

---

## Panel 16: Projects Panel

### Components to Test
1. **Project List**
   - Project cards
   - Phase status
   - Project files

2. **Project Creation**
   - Create project form
   - Project creation controls

### API Endpoints Called
- `GET /api/project/list` - List projects
- `POST /api/project/create` - Create project
- `GET /api/project/{project_id}` - Get project
- `GET /api/project/{project_id}/files` - Get project files
- `POST /api/project/{project_id}/open` - Open project
- `DELETE /api/project/{project_id}` - Delete project

### Buttons/Inputs to Test
1. **Create Project Button** (if exists)
   - ⚠️ **Test**: Opens project creation form
   - ⚠️ **Test**: Calls project creation API

2. **Open Project Button**
   - ⚠️ **Test**: Button calls `openProject()` API
   - ⚠️ **Test**: Sets project root in localStorage

3. **View Files Button**
   - ⚠️ **Test**: Button fetches project files
   - ⚠️ **Test**: Displays project files

4. **Delete Project Button**
   - ⚠️ **Test**: Button shows confirmation dialog
   - ⚠️ **Test**: Calls delete project API
   - ⚠️ **Test**: Removes project from list

### WebSocket Events to Test
- `project:phase_started` - Phase started
- `project:phase_complete` - Phase complete
- `project:phase_progress` - Phase progress
- `project:task_complete` - Task complete
- `project:complete` - Project complete
- `project:failed` - Project failed

### Issues Found
- ⚠️ **Backend not running** - Cannot test project operations
- ⚠️ **Need to verify**: Project list updates via WebSocket

---

## Panel 17: Evidence Panel

### Components to Test
1. **Evidence Bundle List**
   - Bundle table
   - Timestamp, stage, status, promoted, fitness
   - Actions column

2. **Evidence Report**
   - Summary markdown rendering
   - Download links (WS_EVENT_LOG.jsonl, HTTP_TRACE.jsonl)

### API Endpoints Called
- `GET /selfcheck/evidence` - List evidence bundles
- `GET /selfcheck/evidence/{bundle_id}/summary` - Get summary
- `GET /selfcheck/evidence/{bundle_id}/ws_log` - Download WS log
- `GET /selfcheck/evidence/{bundle_id}/http_trace` - Download HTTP trace

### Buttons/Inputs to Test
1. **View Report Button**
   - ⚠️ **Test**: Button calls summary endpoint
   - ⚠️ **Test**: Opens summary modal
   - ⚠️ **Test**: Renders markdown correctly

2. **Download WS Log Button**
   - ⚠️ **Test**: Button downloads WS_EVENT_LOG.jsonl
   - ⚠️ **Test**: File download works

3. **Download HTTP Trace Button**
   - ⚠️ **Test**: Button downloads HTTP_TRACE.jsonl
   - ⚠️ **Test**: File download works

### Issues Found
- ✅ **Fixed**: Evidence directory to check_id mapping
- ✅ **Fixed**: Fitness calculation in check results
- ⚠️ **Backend not running** - Cannot test evidence operations
- ⚠️ **Need to verify**: Summary rendering works correctly
- ⚠️ **Need to verify**: File downloads work correctly

---

## Panel 18: Settings Panel

### Components to Test
1. **Settings Form**
   - Model provider selection
   - Model ID input
   - Feature flags
   - Theme selection

### API Endpoints Called
- `GET /api/config` - Get configuration
- `POST /api/config` - Update configuration (if exists)

### Buttons/Inputs to Test
1. **Model Provider** (select)
   - ✅ Verify selection works
   - ⚠️ **Test**: Options: local, openai, anthropic, etc.

2. **Model ID** (text input)
   - ✅ Verify text input works
   - ⚠️ **Test**: Required when provider selected

3. **Feature Flags** (checkboxes)
   - ✅ Verify checkboxes work
   - ⚠️ **Test**: Toggles feature flags

4. **Theme Toggle** (if exists)
   - ✅ Verify toggle works
   - ⚠️ **Test**: Switches between light/dark themes

5. **Save Settings Button** (if exists)
   - ⚠️ **Test**: Button saves settings to backend
   - ⚠️ **Test**: Shows success message

### Issues Found
- ⚠️ **Backend not running** - Cannot test settings operations
- ⚠️ **Need to verify**: Settings persistence works correctly

---

## Summary of Issues

### Critical Issues
1. ❌ **Backend not running** - All API-dependent tests cannot be executed
2. ⚠️ **WebSocket connection** - Need to verify stable connection (previously fixed)
3. ⚠️ **Evidence Panel** - Fixed check_id mapping, needs testing

### Medium Priority Issues
1. ⚠️ **Input validation** - Need to verify all inputs have proper validation
2. ⚠️ **Error handling** - Need to verify error states display correctly
3. ⚠️ **Loading states** - Need to verify loading indicators work correctly

### Low Priority Issues
1. ⚠️ **UI polish** - Need to verify all UI elements render correctly
2. ⚠️ **Accessibility** - Need to verify keyboard navigation works
3. ⚠️ **Responsive design** - Need to verify mobile/tablet layouts

---

## Next Steps

1. **Start Backend**: `python startback.py`
2. **Verify Backend Health**: `curl http://localhost:8787/health`
3. **Run Manual Tests**: Test each panel systematically
4. **Document Results**: Update this document with test results
5. **Fix Issues**: Address any bugs found during testing

---

## Test Execution Checklist

- [ ] Backend started and healthy
- [ ] Frontend accessible
- [ ] Dashboard Panel tested
- [ ] Chat Panel tested
- [ ] Files Panel tested
- [ ] Plans Panel tested
- [ ] Diffs Panel tested
- [ ] Tests Panel tested
- [ ] Docs Panel tested
- [ ] Audit Panel tested
- [ ] Review Panel tested
- [ ] Security Panel tested
- [ ] Heal Panel tested
- [ ] Swarm Panel tested
- [ ] Memory Panel tested
- [ ] EA Panel tested
- [ ] Improver Panel tested
- [ ] Projects Panel tested
- [ ] Evidence Panel tested
- [ ] Settings Panel tested
- [ ] All issues documented
- [ ] Test report generated

