# Repository Scan Report

## Directory Trees (Max Depth 3)

### backend/
```
backend/
├── __init__.py
├── agent/
│   ├── core_llm.py
│   ├── core.py
│   ├── ea/
│   │   ├── engine.py
│   │   ├── fitness.py
│   │   ├── ops.py
│   │   └── schemas.py
│   ├── memory/
│   │   ├── schema.py
│   │   └── store.py
│   ├── schemas/
│   │   ├── chat.py
│   │   ├── files.py
│   │   ├── memory.py
│   │   ├── plan.py
│   │   └── tasks.py
│   ├── tasks/
│   │   ├── jobs.py
│   │   └── runner.py
│   └── tools/
│       ├── code_search.py
│       ├── diagnostics.py
│       ├── fs_reader.py
│       ├── memory_kv.py
│       ├── vector_index.py
│       └── zip_ingest.py
├── agents/
│   ├── base.py
│   ├── docwriter.py
│   ├── planner.py
│   ├── reviewer.py
│   ├── runner.py
│   ├── security.py
│   └── tester.py
├── api/
│   ├── routes_benchmark.py
│   ├── routes_bridge.py
│   ├── routes_chat.py
│   ├── routes_docs.py
│   ├── routes_ea.py
│   ├── routes_files.py
│   ├── routes_graph.py
│   ├── routes_heal.py
│   ├── routes_ide.py
│   ├── routes_llm.py
│   ├── routes_memory.py
│   ├── routes_quick.py
│   ├── routes_review.py
│   ├── routes_security.py
│   ├── routes_selfcheck.py
│   ├── routes_selftest.py
│   ├── routes_snippets.py
│   ├── routes_swarm.py
│   ├── routes_tasks.py
│   ├── routes_tests.py
│   ├── routes_vcs.py
│   └── routes_ws.py
├── app.py
├── db/
│   ├── models.py
│   └── session.py
└── services/
    ├── benchmark.py
    ├── code_graph.py
    ├── code_reviewer.py
    ├── config.py
    ├── dag_planner.py
    ├── diagnostics.py
    ├── differ.py
    ├── doc_generator.py
    ├── embeddings.py
    ├── events.py
    ├── json_bridge.py
    ├── llm.py
    ├── logging.py
    ├── memory_longterm.py
    ├── mentions.py
    ├── patcher.py
    ├── planner.py
    ├── prompts.py
    ├── quick_edit.py
    ├── security_scanner.py
    ├── security.py
    ├── self_healer.py
    ├── selfcheck.py
    ├── selftest.py
    ├── snippets.py
    ├── swarm.py
    ├── test_runner.py
    └── worktree.py
```

### frontend-react/
```
frontend-react/
├── index.html
├── package.json
├── postcss.config.js
├── src/
│   ├── App.tsx
│   ├── components/
│   │   ├── CommandPalette.tsx
│   │   ├── Header.tsx
│   │   ├── Layout.tsx
│   │   ├── panels/
│   │   │   ├── AuditPanel.tsx
│   │   │   ├── ChatPanel.tsx
│   │   │   ├── DashboardPanel.tsx
│   │   │   ├── DiffsPanel.tsx
│   │   │   ├── DocsPanel.tsx
│   │   │   ├── EAPanel.tsx
│   │   │   ├── FilesPanel.tsx
│   │   │   ├── HealPanel.tsx
│   │   │   ├── MemoryPanel.tsx
│   │   │   ├── PlansPanel.tsx
│   │   │   ├── ReviewPanel.tsx
│   │   │   ├── SecurityPanel.tsx
│   │   │   ├── SwarmPanel.tsx
│   │   │   └── TestsPanel.tsx
│   │   └── Sidebar.tsx
│   ├── hooks/
│   │   └── useWebSocket.ts
│   ├── lib/
│   │   ├── api.ts
│   │   └── utils.ts
│   ├── store/
│   │   └── index.ts
│   ├── index.css
│   └── main.tsx
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

### frontend/
```
frontend/
├── app.js
├── index.html
└── styles.css
```

### scripts/
```
scripts/
├── dev_up.ps1
└── dev_up.sh
```

---

## Config Files

### Found Config Files:
- `backend/services/config.py` - Main Pydantic settings configuration
- `setup_env.py` - Environment file generator script
- `frontend-react/postcss.config.js` - PostCSS config
- `frontend-react/tailwind.config.js` - Tailwind CSS config
- `frontend-react/tsconfig.json` - TypeScript config
- `frontend-react/tsconfig.node.json` - TypeScript Node config
- `frontend-react/vite.config.ts` - Vite build config

### .env Files:
- **No .env file found in repository** (likely gitignored)
- `.env` file is referenced in:
  - `backend/services/config.py` (line 14): `env_file=".env"`
  - `setup_env.py` (creates `.env` file template)

---

## EA_* Environment Variables

### Defined in `backend/services/config.py`:
1. **FEATURE_EA** (alias: `EA_FEATURE`) - Feature flag for EA
2. **EA_POP_SIZE** (default: 12) - Population size
3. **EA_GENERATIONS** (default: 6) - Number of generations
4. **EA_MUTATION_RATE** (default: 0.25) - Mutation rate
5. **EA_CROSSOVER_RATE** (default: 0.6) - Crossover rate
6. **EA_ELITISM** (default: 2) - Elitism count
7. **EA_MAX_CONCURRENCY** (default: 4) - Max concurrent evaluations
8. **EA_WEIGHTS** (default: "tests:0.5,bench:0.2,conf:0.2,files:0.05,sec:0.05") - Fitness weights
9. **EA_MAX_FILES_TOUCHED** (default: 6) - Max files per candidate
10. **EA_ENABLE_BENCH** (default: True) - Enable benchmarking

### Used in Code:
- ✅ All EA_* variables are **actively used** in:
  - `backend/api/routes_ea.py` (lines 62, 70, 82-90, 140, 201)
  - `backend/agent/ea/engine.py` (line 34: `get_settings()`)

### Missing from `setup_env.py`:
- ⚠️ **All EA_* variables are missing from setup_env.py template**
- The template does not include EA configuration section

---

## WS_* Environment Variables

### Search Results:
- ❌ **No WS_* environment variables found**
- WebSocket configuration is **hardcoded** in:
  - `backend/api/routes_ws.py` - WebSocket endpoint (no config needed)
  - `frontend-react/src/hooks/useWebSocket.ts` - Uses URL from API config

### WebSocket Implementation:
- WebSocket endpoint: `/ws` (hardcoded)
- Keep-alive interval: 30 seconds (hardcoded in routes_ws.py line 51)
- Timeout: 60 seconds (hardcoded in routes_ws.py line 72)

---

## Duplicate Environment Loaders

### Found:
1. **Pydantic Settings** (`backend/services/config.py`)
   - Loads `.env` via `SettingsConfigDict(env_file=".env")`
   - Used throughout backend via `get_settings()`

2. **python-dotenv** (`startback.py` line 64-65)
   - Explicitly calls `load_dotenv()` before starting server
   - Uses `os.getenv()` for APP_HOST, APP_PORT

### Analysis:
- ⚠️ **Redundant loading**: Both load `.env` file
- ✅ **Not harmful**: Pydantic Settings will load `.env` automatically
- ⚠️ **Inconsistent**: `startback.py` uses `os.getenv()` directly instead of `get_settings()`
- ✅ **Recommendation**: Remove `load_dotenv()` from `startback.py` and use `get_settings()` consistently

---

## Dead Keys / Missing Keys

### Dead Keys (defined but never used):
- ❌ **None found** - All EA_* keys are actively used

### Missing Keys (used in code but not in setup template):
- ⚠️ **All EA_* keys missing from `setup_env.py`**:
  - `FEATURE_EA`
  - `EA_POP_SIZE`
  - `EA_GENERATIONS`
  - `EA_MUTATION_RATE`
  - `EA_CROSSOVER_RATE`
  - `EA_ELITISM`
  - `EA_MAX_CONCURRENCY`
  - `EA_WEIGHTS`
  - `EA_MAX_FILES_TOUCHED`
  - `EA_ENABLE_BENCH`

### Code Duplication Issues:

1. **`backend/api/routes_ws.py`**:
   - ⚠️ **Duplicate code block** (lines 127-249 duplicate lines 1-125)
   - Same WebSocket endpoint handler defined twice

2. **`setup_env.py`**:
   - ⚠️ **Duplicate code block** (lines 127-246 duplicate lines 1-123)
   - Entire script duplicated in same file

---

## Summary

### ✅ Working:
- All EA_* variables are properly defined and used
- Configuration system is functional
- No dead environment variables

### ⚠️ Issues:
1. **Missing EA config in setup template**: EA_* variables not in `setup_env.py`
2. **Duplicate env loaders**: Both Pydantic and python-dotenv load `.env`
3. **Duplicate code**: `routes_ws.py` has duplicate endpoint handler
4. **Duplicate code**: `setup_env.py` has duplicate script content
5. **No WS_* config**: WebSocket settings are hardcoded (may want to make configurable)

### 📝 Recommendations:
1. Add EA_* section to `setup_env.py` template
2. Remove `load_dotenv()` from `startback.py`, use `get_settings()` instead
3. Remove duplicate code from `routes_ws.py` (lines 127-249)
4. Remove duplicate code from `setup_env.py` (lines 127-246)
5. Consider adding WS_* env vars if WebSocket settings need to be configurable

