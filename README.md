# Elyndra: Autonomous AI Coding Assistant

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.2+-blue.svg)](https://reactjs.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> A production-ready, autonomous AI coding assistant that analyzes, plans, tests, reviews, and improves code autonomously while maintaining strict safety and security guarantees.

## 🎯 Overview

**Elyndra** is an advanced AI coding assistant that combines large language models (LLMs) with autonomous execution capabilities. The system can understand codebases, generate multi-file change plans, execute modifications safely, run tests, and continuously improve code through evolutionary algorithms—all while maintaining complete safety and auditability.

### Key Capabilities

- 🔍 **Code Analysis** - Vector search, code graph traversal, semantic indexing
- 📋 **AI-Powered Planning** - Multi-file change plans with risk assessment
- ✏️ **Diff Generation** - Unified diffs with SHA verification
- 🛡️ **Safe Code Modification** - Isolated Git worktrees for zero-risk changes
- 🧪 **Test Execution** - Multi-framework support (pytest, jest, go, maven)
- 🔎 **Code Review** - Automated PR analysis and recommendations
- 📚 **Documentation** - Auto-generated documentation from code
- 🔒 **Security Scanning** - Vulnerability detection and remediation
- 🔧 **Self-Healing** - Bug detection and automatic fixing
- 🧬 **Evolutionary Algorithm** - Autonomous code improvement through genetic algorithms

## 📊 Project Statistics

- **Backend**: ~7,000+ lines of Python across 30+ modules
- **Frontend**: ~5,000+ lines of TypeScript/React across 20+ components
- **API Routes**: 22+ REST endpoints + WebSocket support
- **Services**: 21+ core services
- **Agents**: 7 specialized agents (Planner, Runner, Reviewer, Tester, DocWriter, Security, Healer)
- **Tools**: 6+ agent tools (filesystem, search, indexing, memory, diagnostics, browser)
- **Database Models**: 10+ SQLAlchemy models
- **Frontend Panels**: 18+ specialized panels

## 🏗️ Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 React Frontend (Vite)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │   Chat   │  │Dashboard │  │  Swarm   │  │ Memory  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Files   │  │  Plans   │  │  Diffs   │  │  Tests  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
└──────────────────────┬──────────────────────────────────┘
                       │ WebSocket + REST API
┌──────────────────────┴──────────────────────────────────┐
│                  FastAPI Backend                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │      Agent Core (LLM + Tool Registry)              │  │
│  │  • Ollama Integration (deepseek-coder-v2:16b)      │  │
│  │  • Streaming Chat                                   │  │
│  │  • Tool Calling                                    │  │
│  └────────────────────────────────────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ FS Reader    │  │ Code Search  │  │ Vector Index │  │
│  │ ZIP Ingest   │  │ Diagnostics  │  │ Memory KV     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Services: Planner, Reviewer, Tester, DocWriter   │  │
│  │  DAG Planner, Worktree Manager, Patcher, Tests    │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────────┐
│                    Storage Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   SQLite     │  │    FAISS     │  │ Audit Logs   │  │
│  │  (Metadata)  │  │ (Embeddings) │  │   (JSONL)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Core Design Principles

1. **Read-Only Server** - Main repository never modified directly
2. **Isolation First** - All writes to isolated Git worktrees
3. **Zero-Fallback Policy** - No mock data, explicit errors
4. **Windows-First Design** - Native long path/UNC support
5. **Safety by Default** - Opt-in filesystem access
6. **Audit Everything** - Complete operation tracking

## 🚀 Quick Start

### Prerequisites

- **Python** 3.11+ (tested with 3.13.2)
- **Node.js** 18+ and npm
- **Ollama** with `deepseek-coder-v2:16b` model (or configure Anthropic/OpenAI)
- **Git** for worktree operations

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/elyndra.git
   cd elyndra
   ```

2. **Set up Python environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   python setup_env.py
   # Edit .env file with your configuration
   ```

4. **Set up frontend**
   ```bash
   cd frontend-react
   npm install
   ```

5. **Start Ollama** (if using local models)
   ```bash
   ollama serve
   ollama pull deepseek-coder-v2:16b
   ```

### Running the Application

1. **Start the backend**
   ```bash
   python startback.py
   ```
   Backend will be available at `http://localhost:8787`

2. **Start the frontend** (in a new terminal)
   ```bash
   python startfront.py
   ```
   Frontend will be available at `http://localhost:3000`

3. **Access the application**
   - Open `http://localhost:3000` in your browser
   - WebSocket connection will be established automatically
   - Start using the AI coding assistant!

## 📚 Documentation

- **[Complete System Audit](docs/COMPLETE_SYSTEM_AUDIT.md)** - Comprehensive architecture and design documentation
- **[API Reference](docs/API.md)** - Complete API documentation
- **[Testing Guide](docs/TESTING.md)** - Testing strategies and commands
- **[Phase Documentation](docs/)** - Development phase summaries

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

### Backend
- **Framework**: FastAPI 0.104+ (async web framework)
- **Server**: Uvicorn (ASGI server)
- **Database**: SQLite with SQLAlchemy 2.0 ORM
- **AI/ML**: 
  - sentence-transformers (embeddings)
  - FAISS (vector search)
  - Ollama (local LLM)
  - Anthropic SDK (Claude API)
  - OpenAI SDK (GPT API)
- **Code Analysis**: tree-sitter (multi-language parsing)
- **VCS**: GitPython (Git operations)

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **State Management**: Zustand
- **UI**: TailwindCSS + Framer Motion
- **Code Editor**: Monaco Editor (VS Code editor)
- **Charts**: Recharts
- **Markdown**: react-markdown

## 🔬 Research Features

### Autonomous Code Improvement

Elyndra includes a sophisticated **Evolutionary Algorithm (EA)** for autonomous code improvement:

- **Population-Based Search**: Explores multiple solution candidates simultaneously
- **Multi-Objective Optimization**: Balances test pass rate, performance, confidence, and code quality
- **Fitness Function**: Weighted combination of metrics (tests 50%, benchmarks 20%, confidence 20%, files 5%, security 5%)
- **Elitism**: Preserves best solutions across generations
- **Safety Limits**: Maximum generations, emergency stop, resource limits

### DAG-Based Execution

- **Deterministic Workflow**: Plan → Diff → Apply → Test → PR
- **Crash Recovery**: Resume tokens enable execution resumption after failures
- **State Persistence**: Execution state saved to disk after each node
- **Dependency Management**: Ensures correct execution order
- **Parallelization**: Independent nodes can run concurrently

### Self-Validation System

- **Self-Check**: Autonomous validation runs with fitness scoring
- **Benchmarking**: Performance benchmarking on code changes
- **Evidence Bundles**: Complete audit trail of all operations
- **Fitness Tracking**: Historical fitness scores and trends

## 🔒 Security & Safety

### Filesystem Access
- **Opt-In Model**: Filesystem access disabled by default
- **Path Validation**: Traversal protection, allowlist validation
- **Windows Support**: Native long path support, UNC paths, file locking retry

### Audit Logging
- **Complete Tracking**: All operations logged (file ops, tool execution, WebSocket events, API calls)
- **Format**: JSONL (one JSON object per line)
- **Location**: `.agent/audit/audit_YYYYMMDD.jsonl`

### Sandbox Isolation
- **Worktree Isolation**: All writes to `.agent/worktrees/` directory
- **Main Repo Protection**: Main repository never modified
- **Isolated Branches**: Each plan gets its own Git branch

## 📈 Performance

- **Code Graph Query**: < 200ms
- **Plan Generation**: 5-10s (LLM-dependent)
- **Diff Generation**: 3-5s (LLM-dependent)
- **Patch Application**: < 500ms (10 files)
- **Test Execution**: 2-30s (framework-dependent)
- **Full Pipeline**: 15-60s (end-to-end)

## 🧪 Testing

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=backend --cov-report=html

# Run specific test category
pytest tests/safety/              # Safety tests
pytest tests/scripts/python/     # Integration and E2E tests

# PowerShell diagnostic tests
.\tests\scripts\ps1\test_diagnostics.ps1
```

### Test Organization

- **Unit Tests**: `backend/tests/` (pytest structure)
- **Integration Tests**: `tests/scripts/python/integration/`
- **E2E Tests**: `tests/scripts/python/e2e/`
- **Safety Tests**: `tests/safety/`
- **PowerShell Scripts**: `tests/scripts/ps1/`

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

1. Follow the Quick Start guide above
2. Install development dependencies:
   ```bash
   pip install -r requirements-dev.txt
   ```
3. Run linting and type checking:
   ```bash
   ruff check backend/
   mypy backend/
   ```

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [FastAPI](https://fastapi.tiangolo.com/) and [React](https://reactjs.org/)
- LLM integration via [Ollama](https://ollama.ai/), [Anthropic](https://www.anthropic.com/), and [OpenAI](https://openai.com/)
- Vector search powered by [FAISS](https://github.com/facebookresearch/faiss)
- Code parsing with [tree-sitter](https://tree-sitter.github.io/tree-sitter/)

## 📧 Contact

For questions, issues, or contributions, please open an issue on GitHub or contact the maintainers.

---

**Built with a commitment to production quality, safety, and autonomous intelligence.**

*Elyndra - Making AI-assisted development safer and more autonomous.*
