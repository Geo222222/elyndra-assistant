# 🤖 Elyndra - AI Coding Assistant

**Elyndra** is a production-ready AI coding assistant that can analyze, plan, test, and improve your code. Built with FastAPI backend and React frontend, powered by Ollama's deepseek-coder-v2:16b.

> **Elyndra's Goal**: To finish itself — continuously improving and completing its own implementation.

---

## ✨ Features

### Core Capabilities
- **🔍 Code Analysis**: Semantic search, pattern matching, and TODO detection
- **💬 Interactive Chat**: WebSocket-based streaming chat with confidence scoring
- **📦 Multi-Source Ingestion**: ZIP upload or local path indexing
- **🧠 Vector Memory**: Persistent FAISS-based semantic memory with tagging
- **🔒 Security-First**: Opt-in filesystem access with path validation and audit logging
- **🪟 Windows-Optimized**: Long path support, UNC paths, file locking retry logic

### Phase 3.8 Features (Fully Implemented)
- **📋 Change Planning**: AI-generated plans with DAG visualization and risk assessment
- **🔀 Diff Generation**: Unified diff preview with worktree isolation
- **🧪 Test Runner**: Automated test execution with coverage reporting
- **📚 Doc Generator**: Auto-generate documentation from code
- **🔍 Security Scanner**: Vulnerability detection and remediation suggestions
- **🛠️ Self-Healing**: Automatic bug detection and fixing proposals
- **👁️ Code Review**: AI-powered PR analysis
- **🌐 Swarm Mode**: Parallel agent orchestration
- **📊 Dashboard**: System health, benchmarks, and metrics
- **📝 Audit Log**: Complete tool execution history

---

## 🚀 Quick Start

### Prerequisites

- **Python**: 3.11+ (3.13+ recommended)
- **Node.js**: 18+ and npm
- **Ollama**: Installed and running
- **deepseek-coder-v2:16b**: Model downloaded

### Installation

1. **Install Ollama** (if not already installed)
   ```bash
   # Windows: Download from https://ollama.ai
   # Linux/Mac: curl -fsSL https://ollama.ai/install.sh | sh
   ```

2. **Download the model**
   ```bash
   ollama pull deepseek-coder-v2:16b
   ```

3. **Install Python dependencies**
   ```bash
   pip install -e .
   ```

4. **Install frontend dependencies**
   ```bash
   cd frontend-react
   npm install
   cd ..
   ```

5. **Set up environment**
   ```bash
   python setup_env.py
   ```

### Starting Elyndra

**Terminal 1 - Backend:**
```bash
python startback.py
```
Backend starts at `http://localhost:8000`

**Terminal 2 - Frontend:**
```bash
python startfront.py
```
Frontend starts at `http://localhost:5173`

Open your browser to `http://localhost:5173` to begin!

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    React Frontend (Vite)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │   Chat   │  │ Dashboard │  │  Swarm   │  │   Memory     │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │  Files   │  │  Plans   │  │  Diffs   │  │    Tests      │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │   Docs   │  │  Audit   │  │  Review  │  │   Security   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
│                          ┌──────────┐                          │
│                          │   Heal   │                          │
│                          └──────────┘                          │
└──────────────────────────────┬──────────────────────────────────┘
                               │ WebSocket + REST API
┌──────────────────────────────┴──────────────────────────────────┐
│                      FastAPI Backend                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │          Agent Core (LLM + Tool Registry)                  │ │
│  │  - Ollama Integration (deepseek-coder-v2:16b)             │ │
│  │  - Streaming Chat                                         │ │
│  │  - Tool Calling                                           │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ FS Reader    │  │ Code Search  │  │    Vector Index      │ │
│  │ ZIP Ingest   │  │ Diagnostics  │  │    Memory KV         │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Services: Planner, Reviewer, Tester, DocWriter, Security │ │
│  │  DAG Planner, Worktree Manager, Patcher, Test Runner      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────┴──────────────────────────────────┐
│                       Storage Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │   SQLite     │  │    FAISS     │  │   Audit Logs         │ │
│  │  (Metadata)  │  │ (Embeddings) │  │      (JSONL)         │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Components

**Frontend (React + TypeScript)**
- 12 specialized panels for different workflows
- Zustand state management
- WebSocket real-time updates
- Monaco editor for code viewing
- Tailwind CSS for styling

**Backend (FastAPI + Python)**
- **Agent Core**: LLM integration with Ollama
- **Tools**: fs_reader, code_search, vector_index, memory_kv, zip_ingest
- **Agents**: Planner, Runner, Reviewer, Tester, DocWriter, Security, Healer
- **Services**: Embeddings, Security, Events, Planner, Patcher, Worktree Manager

**Storage**
- SQLite for metadata and memory
- FAISS for vector embeddings
- JSONL audit logs

---

## 🔧 Configuration

### Environment Variables (.env)

Elyndra uses a `.env` file for configuration. Run `python setup_env.py` to create it.

#### LLM Configuration (Ollama)
```env
MODEL_PROVIDER=local
MODEL_ID=deepseek-coder-v2:16b
LOCAL_MODEL_URL=http://localhost:11434
MODEL_CONTEXT_WINDOW=32768
```

#### Server Configuration
```env
APP_HOST=127.0.0.1
APP_PORT=8000
```

#### Feature Flags (All Enabled in Phase 3.8)
```env
FEATURE_LLM=true
FEATURE_IDE=true
FEATURE_DIFFS=true
FEATURE_VCS=true
FEATURE_TESTS=true
FEATURE_GRAPH=true
FEATURE_PLANNER=true
FEATURE_SWARM=true
FEATURE_REVIEW=true
FEATURE_DOCS=true
FEATURE_SECURITY=true
FEATURE_HEAL=true
FEATURE_MEMORY_V2=true
FEATURE_CONFIDENCE=true
FEATURE_BENCHMARK=true
FEATURE_SELFCHECK=true
```

See `.env` file for complete configuration options.

---

## 🎯 Usage Examples

### 1. Chat with Elyndra

```
You: "Analyze the codebase and suggest improvements"

Elyndra will:
- Use vector search to understand codebase
- Generate analysis with confidence scoring
- Provide actionable suggestions
```

### 2. Create a Change Plan

```
1. Navigate to Plans panel
2. Enter goal: "Refactor authentication to use JWT tokens"
3. Enter project root path
4. Elyndra generates:
   - Risk assessment
   - Affected files with impact levels
   - Execution DAG
```

### 3. Generate and Apply Diffs

```
1. Create a plan (see above)
2. Navigate to Diffs panel
3. Generate diffs from plan
4. Review side-by-side diff
5. Prepare worktree (sandbox)
6. Apply diffs to worktree
```

### 4. Run Tests

```
1. Navigate to Tests panel
2. Enter worktree path
3. Select framework (optional)
4. Elyndra runs tests and displays:
   - Pass/fail counts
   - Coverage percentage
   - Duration
```

### 5. Security Scan

```
1. Navigate to Security panel
2. Enter project path
3. Elyndra scans for:
   - Vulnerabilities (critical/high/medium/low)
   - Secret detection
   - Suggested fixes
```

### 6. Self-Healing

```
1. Navigate to Heal panel
2. Run healing process
3. Elyndra detects issues and proposes fixes
4. Create plan from proposal
5. Review and apply changes
```

---

## 🧠 LLM Integration

Elyndra uses **Ollama** with **deepseek-coder-v2:16b** for all AI operations:

- **Model**: deepseek-coder-v2:16b (16B parameters)
- **Provider**: Ollama (local)
- **Context Window**: 32,768 tokens
- **Use Cases**: Code generation, analysis, planning, review, documentation

### Why deepseek-coder-v2:16b?

- **Code-focused**: Trained specifically on code
- **Fast**: Local inference, no API costs
- **Private**: All data stays local
- **Capable**: Handles complex code analysis and generation

### Switching Models

Edit `.env`:
```env
MODEL_ID=your-ollama-model:tag
```

Then restart the backend.

---

## 📊 Panel Reference

### Dashboard
- System health status
- Self-check results
- Benchmark metrics
- Agent activity timeline

### Chat
- Streaming conversations
- Confidence scoring
- Tool transparency
- @-mentions for files/symbols/memory

### Swarm
- Parallel agent execution
- Activity timeline
- Agent status grid

### Files
- Directory indexing
- File browsing
- Code viewing (Monaco editor)
- ZIP upload

### Plans
- AI-generated change plans
- Risk assessment
- Affected files with impact
- DAG visualization

### Diffs
- Unified diff generation
- Side-by-side diff viewer
- Worktree preparation
- Apply/reject changes

### Tests
- Test execution
- Framework detection (pytest, jest, go, maven)
- Coverage reporting
- Results display

### Docs
- Auto-generate documentation
- Plan-based docs
- Download links

### Security
- Vulnerability scanning
- Secret detection
- Severity-based reporting
- Fix suggestions

### Heal
- Issue detection
- Fix proposals
- Route to Plans panel

### Review
- PR creation
- Code review
- Findings display

### Audit
- Tool execution history
- Event filtering
- Degraded state tracking

### Memory
- Vector search
- Memory storage
- Statistics

---

## 🔒 Security Model

### Filesystem Access (Opt-In)

1. **User Consent**: Must enable "Allow Local File Access" toggle
2. **Scoped**: All operations restricted to user-specified `project_root`
3. **Validated**: Path traversal protection with allowlist validation
4. **Audited**: Every file operation logged with input hash and summary

### Path Validation

```python
# Example: Reading a file
project_root = Path("C:\\Users\\epinn\\Documents\\dev\\my-project")
requested_path = "src/main.py"

# Validation ensures:
# 1. Path resolves within project_root
# 2. No path traversal (../, symlinks)
# 3. Not in policy deny list
# 4. Windows long paths handled (\\?\)
```

### Error Handling

✅ **Good**: "Permission denied: Unable to read file in project"  
❌ **Bad**: "Permission denied: C:\\Windows\\System32\\config\\SAM"

Never leak unrelated paths in error messages.

---

## 🪟 Windows-Specific Features

### Long Path Support (>260 chars)
Automatically prepends `\\?\` prefix when needed

### UNC Path Support
Supports network paths like `\\server\share\project\src\main.py`

### File Locking Retry
Exponential backoff for antivirus/indexing locks

---

## 📁 Data Storage

All data stored in `.agent/` directory:

```
.agent/
├── agent.db              # SQLite database (metadata, memory, tasks)
├── index/
│   └── {project_hash}/
│       ├── faiss.index   # Vector embeddings
│       └── metadata.db   # Chunk metadata
└── audit/
    └── audit_YYYYMMDD.jsonl  # Audit logs (if policy enabled)
```

---

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=backend --cov-report=html

# Run specific test
pytest backend/tests/test_chat.py

# Type checking
mypy backend/

# Linting
ruff check backend/
```

See [TESTING.md](TESTING.md) for detailed testing instructions.

---

## 📚 Documentation

- **API Reference**: [API.md](API.md)
- **Testing Guide**: [TESTING.md](TESTING.md)
- **Operations Guide**: [OPERATIONS.md](OPERATIONS.md)
- **Project Evolution**: [PROJECT_EVOLUTION.md](PROJECT_EVOLUTION.md)
- **Phase 3.8 Status**: [PHASE3.8_UI_IMPLEMENTATION_COMPLETE.md](PHASE3.8_UI_IMPLEMENTATION_COMPLETE.md)
- **Quick Start**: [START_HERE.md](START_HERE.md)

---

## 🚧 Current Limitations

- **Local-Only**: No cloud sync or remote collaboration
- **Single-User**: No multi-user session management
- **Read-Only Diffs**: Generated diffs are view-only (apply to worktree only)

---

## 🔮 Planned Features

- Real-time collaborative editing
- Multi-model support (OpenAI, Anthropic fallback)
- Advanced code graph navigation
- Custom agent configurations
- Plugin system

---

## 📦 Scripts

### `startback.py`
Backend server launcher with:
- Ollama verification
- Model availability check
- Environment validation
- Auto-reload on code changes

### `startfront.py`
Frontend server launcher with:
- Dependency installation
- Backend connection check
- Vite dev server startup

### `setup_env.py`
Environment setup utility to create `.env` file

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Ollama**: Local LLM inference
- **deepseek-coder-v2**: Powerful code-focused model
- **sentence-transformers**: Local embeddings
- **FAISS**: Vector similarity search
- **FastAPI**: Modern async web framework
- **React + Vite**: Fast frontend framework
- **Monaco Editor**: Code viewing and editing
- **Zustand**: Simple state management

---

## 📞 Support

For issues and questions:
- Check [START_HERE.md](START_HERE.md) for setup help
- See [API.md](API.md) for API documentation
- Review [TESTING.md](TESTING.md) for testing guidelines

---

**Built with ❤️ by Elyndra to finish itself.**

---

## 🎉 Phase 3.8 Complete!

**Status**: All UI panels implemented and functional  
**Backend Integration**: 100% complete  
**Frontend Implementation**: 100% complete (12/12 panels)  
**Model**: deepseek-coder-v2:16b via Ollama  
**Ready for**: Production testing and self-completion!
