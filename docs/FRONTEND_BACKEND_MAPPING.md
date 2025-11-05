# Frontend-Backend Interface Mapping

## Complete Tab-by-Tab Functionality Guide

This document maps every frontend panel to its corresponding backend routes and services.

---

## 📊 **Dashboard** (`DashboardPanel.tsx`)

### Frontend Purpose:
- **System status overview**: Self-check status, active agents, benchmarks, execution progress
- **Metrics display**: Test pass rates, coverage, execution times
- **Activity timeline**: Recent agent activities and benchmarks

### Backend Routes:
- **`GET /selfcheck/status?id={id}`** (`routes_selfcheck.py`)
  - Gets self-check run status (passing/failing, metrics, artifacts)
  - Called by `startSelfCheck()` action
- **WebSocket events** (`routes_ws.py`)
  - `activity`: Agent status updates (working/complete/error)
  - `benchmark`: Benchmark progress and results
  - `execution`: Execution progress (stage, percent)

### Backend Services:
- **`backend/services/selfcheck.py`**: Runs selftest + benchmark
- **`backend/services/benchmark.py`**: Executes benchmark presets
- **`backend/services/events.py`**: Broadcasts WebSocket events

### Key Features:
✅ Auto-starts self-check on mount  
✅ Real-time agent activity tracking  
✅ Benchmark history and metrics  
✅ Execution progress bars  

---

## 💬 **Chat** (`ChatPanel.tsx`)

### Frontend Purpose:
- **AI coding assistant**: Interactive chat with LLM-powered agent
- **Project context**: Set project root, auto-index codebase
- **Tool execution**: Agent can call tools (filesystem, code search, etc.)
- **Confidence display**: Shows reasoning and sources for responses

### Backend Routes:
- **`POST /chat`** (`routes_chat.py`)
  - Creates chat session, returns session ID
- **`WS /chat/stream?session_id={id}`** (`routes_chat.py`)
  - **WebSocket endpoint** for streaming chat responses
  - Processes user messages through LLM agent
  - Streams tool calls, responses, and updates

### Backend Services:
- **`backend/agent/core_llm.py`**: `LLMAgent` class
  - Processes messages, executes tools, generates responses
- **`backend/services/llm.py`**: LLM provider interface (Anthropic, OpenAI, Local)
- **`backend/agent/tools/*`**: Tool registry (filesystem, code search, memory, vector index, etc.)

### Key Features:
✅ Real-time streaming responses  
✅ Project root setting with auto-indexing  
✅ Tool calling (browse files, search code, query memory)  
✅ Confidence scores with reasoning  
✅ Session persistence via WebSocket  

---

## 📁 **Files** (`FilesPanel.tsx`)

### Frontend Purpose:
- **File browser**: Navigate project files, view code
- **Index management**: Index project for code search
- **ZIP upload**: Upload and index project ZIP files
- **Code editor**: Monaco editor for viewing/editing files

### Backend Routes:
- **`POST /files/upload-zip`** (`routes_files.py`)
  - Uploads ZIP file, extracts, indexes project
- **`POST /files/index-path`** (`routes_files.py`)
  - Indexes a directory path for code search
  - Uses vector index and code graph
- **`GET /files/list-directory`** (`routes_files.py`)
  - Lists directory contents (for DirectoryBrowser component)
  - Returns files and subdirectories

### Backend Services:
- **`backend/agent/tools/vector_index.py`**: FAISS-based code indexing
- **`backend/services/graph.py`**: Code graph building (tree-sitter)
- **`backend/agent/tools/fs_reader.py`**: File system operations

### Key Features:
✅ Directory browser integration  
✅ Pattern-based filtering (include/exclude)  
✅ Vector indexing for semantic search  
✅ Code graph building  
✅ ZIP extraction and indexing  

---

## 🎯 **Plans** (`PlansPanel.tsx`)

### Frontend Purpose:
- **Change plan generation**: Create AI-generated plans for code modifications
- **Plan visualization**: Display files, actions, impact, risk scores
- **Plan management**: View current plan, risk assessment

### Backend Routes:
- **`POST /ide/plan`** (`routes_ide.py`)
  - Generates multi-file change plan
  - Returns plan JSON with files, actions, risk score, rationale

### Backend Services:
- **`backend/services/planner.py`**: `generate_plan()`
  - Uses LLM to analyze goal, identify files, generate actions
  - Calculates risk scores, impact assessments

### Key Features:
✅ Goal-based plan generation  
✅ File-level action planning  
✅ Risk score calculation  
✅ Impact assessment (low/medium/high)  
✅ Rationale for each change  

---

## 🔀 **Diffs** (`DiffsPanel.tsx`)

### Frontend Purpose:
- **Diff generation**: Generate unified diffs from plans
- **Diff viewer**: Side-by-side diff display (Monaco DiffEditor)
- **Worktree management**: Prepare git worktrees for safe patching
- **Diff application**: Apply diffs to worktrees

### Backend Routes:
- **`POST /ide/diff`** (`routes_ide.py`)
  - Generates unified diff from plan ID
  - Returns diff text in standard format
- **`POST /vcs/prepare-worktree`** (`routes_vcs.py`)
  - Creates git worktree for safe isolation
  - Returns worktree path
- **`POST /vcs/apply-diff`** (`routes_vcs.py`)
  - Applies unified diff to worktree
  - Commits changes if requested

### Backend Services:
- **`backend/services/differ.py`**: `generate_diffs()`
  - Converts plans to unified diffs
- **`backend/services/worktree.py`**: Git worktree management
- **`backend/services/patcher.py`**: Patch application

### Key Features:
✅ Plan-to-diff conversion  
✅ Side-by-side diff visualization  
✅ Isolated worktree creation  
✅ Safe diff application  
✅ Commit management  

---

## 🧪 **Tests** (`TestsPanel.tsx`)

### Frontend Purpose:
- **Test execution**: Run tests in worktree (pytest, jest, go test, maven)
- **Test results**: Display pass/fail counts, coverage, duration
- **Framework detection**: Auto-detect or manual selection
- **Test polling**: Real-time status updates

### Backend Routes:
- **`POST /tests/run`** (`routes_tests.py`)
  - Runs tests in worktree
  - Returns test_id, results (passed/failed/skipped), coverage, duration
- **`GET /tests/status?test_id={id}`** (`routes_tests.py`)
  - Gets test run status and results

### Backend Services:
- **`backend/services/test_runner.py`**: `TestRunner` class
  - Detects framework (pytest, jest, go, maven)
  - Executes tests, parses output, calculates coverage

### Key Features:
✅ Multi-framework support  
✅ Real-time result polling  
✅ Coverage calculation  
✅ Test artifact storage  
✅ Error reporting  

---

## 🗄️ **Memory** (`MemoryPanel.tsx`)

### Frontend Purpose:
- **Memory storage**: Store notes, facts, plans, diffs, tests
- **Memory search**: Semantic search across stored memories
- **Memory management**: View, delete, star important memories
- **Statistics**: Total memories, by type

### Backend Routes:
- **`POST /memory/store`** (`routes_memory.py`)
  - Stores content in vector memory (FAISS)
  - Returns memory ID and metadata
- **`POST /memory/search`** (`routes_memory.py`)
  - Searches memory with semantic similarity
  - Returns top-k results with scores
- **`GET /memory/stats`** (`routes_memory.py`)
  - Gets memory statistics (counts, types)

### Backend Services:
- **`backend/services/memory_kv.py`**: Memory storage and retrieval
- **`backend/services/embeddings.py`**: Sentence-Transformers for embeddings
- **FAISS**: Vector similarity search

### Key Features:
✅ Vector-based semantic search  
✅ Type-based organization (note, fact, plan, diff, test)  
✅ Metadata tagging  
✅ Scope management (project, global, org)  
✅ Statistics tracking  

---

## 📚 **Docs** (`DocsPanel.tsx`)

### Frontend Purpose:
- **Documentation generation**: Auto-generate docs from code
- **Doc types**: Docstrings, README, API documentation
- **Plan integration**: Generate docs based on plan changes

### Backend Routes:
- **`POST /docs/generate`** (`routes_docs.py`)
  - Starts documentation generation
  - Returns run_id for status polling
- **`GET /docs/status?run_id={id}`** (`routes_docs.py`)
  - Gets generation status and results

### Backend Services:
- **`backend/services/doc_generator.py`**: `generate_docs()`, `get_docs_status()`
  - Analyzes code structure
  - Generates docstrings, README, API docs
  - Uses LLM for intelligent documentation

### Key Features:
✅ Multi-type documentation  
✅ Plan-based doc generation  
✅ Progress tracking  
✅ Generated file downloads  

---

## 👁️ **Review** (`ReviewPanel.tsx`)

### Frontend Purpose:
- **Code review**: AI-powered PR creation and review
- **PR management**: Create PRs with title, body, base branch
- **Review results**: Display findings, suggestions, fix diffs

### Backend Routes:
- **`POST /review/pr`** (`routes_review.py`)
  - Starts code review
  - Returns review_id and findings
- **`GET /review/status?review_id={id}`** (`routes_review.py`)
  - Gets review status and results
- **`POST /review/apply-fixes`** (`routes_review.py`)
  - Applies suggested fixes to worktree

### Backend Services:
- **`backend/services/code_reviewer.py`**: `review_pr()`
  - Static analysis + LLM review
  - Generates findings with severity
  - Creates fix diffs for suggestions

### Key Features:
✅ AI-powered code review  
✅ Static analysis integration  
✅ Fix suggestion generation  
✅ PR creation workflow  
✅ Finding severity levels  

---

## 🛡️ **Security** (`SecurityPanel.tsx`)

### Frontend Purpose:
- **Security scanning**: Vulnerability detection and remediation
- **Scan types**: SAST-lite, dependency audit, secret detection
- **Issue display**: Severity-based grouping (critical, high, medium, low)
- **Remediation**: View and apply security fixes

### Backend Routes:
- **`POST /security/scan`** (`routes_security.py`)
  - Starts security scan
  - Returns scan_id and findings
- **`GET /security/status?scan_id={id}`** (`routes_security.py`)
  - Gets scan status and results

### Backend Services:
- **`backend/services/security.py`**: `scan_security()`, `get_scan_status()`
  - SAST (Static Application Security Testing)
  - Dependency vulnerability scanning
  - Secret detection (API keys, passwords)
  - Remediation suggestions

### Key Features:
✅ Multi-scan type support  
✅ Severity-based categorization  
✅ Remediation guidance  
✅ Real-time progress tracking  

---

## 🔧 **Self-Heal** (`HealPanel.tsx`)

### Frontend Purpose:
- **Automatic bug fixing**: Detect and fix test failures automatically
- **Patch generation**: LLM generates patches for failing tests
- **Patch verification**: Tests patches before application
- **Plan integration**: Convert healing proposals to plans

### Backend Routes:
- **`POST /heal/run`** (`routes_heal.py`)
  - Starts self-healing process
  - Returns heal_id and verified patches
- **`GET /heal/status?heal_id={id}`** (`routes_heal.py`)
  - Gets healing status and results

### Backend Services:
- **`backend/services/self_healer.py`**: `run_heal()`
  - Detects test failures
  - Uses LLM + evolutionary algorithm to generate patches
  - Verifies patches with test runner
  - Applies verified patches

### Key Features:
✅ Automatic bug detection  
✅ LLM-powered patch generation  
✅ Evolutionary algorithm for optimal patches  
✅ Patch verification before application  
✅ Test-driven healing  

---

## 👥 **Agents** (`SwarmPanel.tsx`)

### Frontend Purpose:
- **Multi-agent orchestration**: View and manage parallel agent execution
- **Agent status**: Planner, Runner, Reviewer, Tester, DocWriter, Security
- **Activity timeline**: Real-time agent activity and coordination
- **DAG visualization**: Shows agent pipeline flow

### Backend Routes:
- **`POST /swarm/run`** (`routes_swarm.py`)
  - Starts swarm execution
  - Returns swarm_id
- **`GET /swarm/status?swarm_id={id}`** (`routes_swarm.py`)
  - Gets swarm status and aggregated results

### Backend Services:
- **`backend/services/swarm.py`**: `run_swarm()`
  - Orchestrates 6 agents in DAG:
    - **Planner** → **Runner** → (**Reviewer**, **Tester**, **DocWriter**, **Security**) (parallel)
  - Coordinates parallel execution
  - Aggregates results

### Key Features:
✅ Parallel agent execution  
✅ DAG-based workflow  
✅ Real-time activity tracking  
✅ Agent coordination  
✅ Result aggregation  

---

## 📈 **EA Mode** (`EAPanel.tsx`)

### Frontend Purpose:
- **Evolutionary Algorithm**: Evolve code generation strategies
- **Candidate management**: View generations, fitness scores, metrics
- **Promotion**: Promote best candidates to production
- **Visualization**: Fitness over time, chromosome visualization

### Backend Routes:
- **`POST /ea/start`** (`routes_ea.py`)
  - Starts EA run
  - Returns run_id
- **`GET /ea/status?run_id={id}`** (`routes_ea.py`)
  - Gets EA run status, generations, candidates, best fitness
- **`POST /ea/promote`** (`routes_ea.py`)
  - Promotes candidate to production

### Backend Services:
- **`backend/agent/ea/engine.py`**: Evolutionary Algorithm engine
  - Population generation
  - Fitness evaluation (tests, benchmarks, confidence)
  - Selection, crossover, mutation
  - Generation evolution

### Key Features:
✅ Population-based optimization  
✅ Multi-objective fitness (tests, benchmarks, confidence)  
✅ Chromosome encoding (planner style, file cap, test focus, etc.)  
✅ Candidate promotion  
✅ Generation tracking  

---

## ✨ **Self-Improve** (`ImproverPanel.tsx`)

### Frontend Purpose:
- **Self-improvement orchestrator**: Autonomous system improvement
- **Champion-Challenger**: A/B testing new solutions vs baseline
- **Approval workflow**: Review and approve improvements
- **MAP-Elites**: Quality-diversity exploration
- **Dashboard**: Statistics, champions, challengers, approvals

### Backend Routes:
- **`POST /improver/cycle`** (`routes_improver.py`)
  - Starts improvement cycle
  - Returns cycle_id
- **`GET /improver/champions`** (`routes_improver.py`)
  - Lists champion tools (baseline solutions)
- **`GET /improver/challengers`** (`routes_improver.py`)
  - Lists challenger tools (candidates)
- **`POST /improver/approve`** (`routes_improver.py`)
  - Approves improvement for promotion
- **`GET /improver/approvals`** (`routes_improver.py`)
  - Lists pending approvals
- **`GET /improver/dashboard`** (`routes_improver.py`)
  - Gets orchestrator dashboard (statistics, champions, challengers)
- **`GET /improver/map-elites`** (`routes_improver.py`)
  - Gets MAP-Elites exploration statistics
- **`POST /improver/rollback`** (`routes_improver.py`)
  - Triggers rollback for regressed tools

### Backend Services:
- **`backend/services/improvement_orchestrator.py`**: `ImprovementOrchestrator`
  - Champion-Challenger A/B testing
  - UCB1 Bandit for trial allocation
  - Fitness calculation (hard gates + weighted metrics)
  - Rollback monitoring
- **`backend/services/fitness.py`**: `FitnessCalculator`
  - Calculates fitness scores
- **`backend/services/bandit.py`**: `UCB1Bandit`
  - Optimal trial allocation
- **`backend/services/rollback_monitor.py`**: `RollbackMonitor`
  - Tracks promoted tools, monitors for regressions
- **`backend/services/map_elites.py`**: MAP-Elites algorithm
  - Quality-diversity exploration
- **`backend/services/tool_generator.py`**: `ToolGenerator`
  - Generates new tools with evolutionary algorithm
- **`backend/services/experience_tracker.py`**: `ExperienceTracker`
  - Tracks tool execution experiences
- **`backend/services/feedback_loop.py`**: `FeedbackLoop`
  - Evaluates tool performance, generates improvements

### Key Features:
✅ Champion-Challenger A/B testing  
✅ UCB1 Bandit trial allocation  
✅ MAP-Elites quality-diversity  
✅ Fitness-based selection  
✅ Approval workflow  
✅ Rollback on regression  
✅ Tool generation  
✅ Experience tracking  

---

## 📋 **Audit** (`AuditPanel.tsx`)

### Frontend Purpose:
- **Audit log**: Complete tool execution history
- **Event filtering**: Filter by event type
- **Export**: Download audit logs
- **Event details**: Tool calls, results, errors, timestamps

### Backend Routes:
- **`GET /audit/logs`** (via WebSocket events or direct API)
  - Gets audit log events
- **`GET /audit/export`** (planned)
  - Exports audit logs as JSON/CSV

### Backend Services:
- **`backend/services/audit.py`**: Audit logging
  - Logs all tool calls
  - Records execution results
  - Tracks errors and warnings
- **`backend/services/events.py`**: WebSocket event broadcasting
  - Broadcasts audit events in real-time

### Key Features:
✅ Complete execution history  
✅ Event type filtering  
✅ Real-time updates via WebSocket  
✅ Export functionality (planned)  
✅ Error tracking  

---

## 🔗 **Data Flow Summary**

### Request Flow:
```
Frontend Panel → API Route → Backend Service → Tools/LLM → Response
```

### WebSocket Flow:
```
Frontend Panel → WebSocket Connection → Backend Event Broadcaster → Real-time Updates
```

### Key Integration Points:
- **WebSocket**: Chat, Dashboard, Agents, Audit (real-time updates)
- **Vector Index**: Files, Chat, Memory (semantic search)
- **LLM**: Chat, Plans, Diffs, Review, Heal, Docs, Security (AI-powered)
- **Git Worktrees**: Diffs, Tests, Review, Heal (isolated changes)
- **Test Runner**: Tests, Heal, EA (verification)
- **Evolutionary Algorithm**: Heal, EA, Self-Improve (optimization)

---

## 📊 **Feature Flags**

Each feature can be enabled/disabled via `backend/services/config.py`:
- `FEATURE_LLM`: LLM integration
- `FEATURE_DIFFS`: Diff generation
- `FEATURE_PLANS`: Plan generation
- `FEATURE_TESTS`: Test execution
- `FEATURE_HEAL`: Self-healing
- `FEATURE_REVIEW`: Code review
- `FEATURE_SECURITY`: Security scanning
- `FEATURE_SWARM`: Multi-agent swarm
- `FEATURE_EA`: Evolutionary algorithm
- `FEATURE_IMPROVER`: Self-improvement orchestrator
- `FEATURE_MEMORY_V2`: Vector memory
- `FEATURE_GRAPH`: Code graph
- `FEATURE_SELFCHECK`: Self-check runs

---

**Status**: ✅ Complete mapping of all 15 frontend panels to backend functionality!

