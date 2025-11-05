# SQLAlchemy Models & Database Schema Analysis

## All SQLAlchemy Models

### Models by Table Name

| Model Class | Table Name | Purpose |
|-------------|------------|---------|
| `MemoryItem` | `memory_items` | Memory item storage |
| `VectorChunk` | `vector_chunks` | Vector index chunk metadata |
| `Task` | `tasks` | Background task tracking |
| `Symbol` | `symbols` | Code symbol for graph indexing |
| `Reference` | `references` | Symbol reference for code graph |
| `Metric` | `metrics` | Telemetry metrics |
| `Plan` | `plans` | Change plan for code modifications |
| **`EARun`** | **`ea_runs`** | **Evolutionary Algorithm run state** |
| **`EACandidate`** | **`ea_candidates`** | **Evolutionary Algorithm candidate result** |

**Total**: 9 models

---

## EARun Model Details

**Location**: `backend/db/models.py`, lines 116-141

### Table: `ea_runs`

### Columns

| Column Name | Python Type | SQLAlchemy Type | Nullable | Default | Indexed | Description |
|-------------|-------------|-----------------|----------|---------|---------|-------------|
| `id` | `str` | `String(36)` | NO | `uuid.uuid4()` | PRIMARY KEY | Run ID (UUID) |
| `created_at` | `datetime` | `DateTime` | NO | `datetime.utcnow` | ✅ YES | Creation timestamp |
| `updated_at` | `datetime` | `DateTime` | NO | `datetime.utcnow`, `onupdate=...` | NO | Last update timestamp |
| `config_json` | `dict[str, Any]` | `JSON` | NO | None | NO | EA configuration (JSON) |
| `status` | `str` | `String(20)` | NO | `"running"` | NO | Status: `running`, `stopped`, `complete`, `failed` |
| `generation` | `int` | `Integer` | NO | `0` | NO | Current generation number |
| `best_candidate_id` | `str \| None` | `String(36)` | ✅ YES | None | NO | ID of best candidate |
| `best_fitness` | `float \| None` | `Float` | ✅ YES | None | NO | Best fitness score |

### Indexes

- **Primary Key**: `id`
- **Index**: `created_at` (for sorting by creation time)

### Methods

- `as_dict() -> dict[str, Any]`: Convert model to dictionary (includes ISO-formatted timestamps)

### SQL Schema (Generated)

```sql
CREATE TABLE ea_runs (
    id VARCHAR(36) PRIMARY KEY,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    config_json JSON NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'running',
    generation INTEGER NOT NULL DEFAULT 0,
    best_candidate_id VARCHAR(36),
    best_fitness REAL,
    INDEX idx_ea_runs_created_at (created_at)
);
```

---

## EACandidate Model Details

**Location**: `backend/db/models.py`, lines 144-190

### Table: `ea_candidates`

### Columns

| Column Name | Python Type | SQLAlchemy Type | Nullable | Default | Indexed | Description |
|-------------|-------------|-----------------|----------|---------|---------|-------------|
| `id` | `str` | `String(36)` | NO | `uuid.uuid4()` | PRIMARY KEY | Candidate ID (UUID) |
| `run_id` | `str` | `String(36)` | NO | None | ✅ YES | Foreign key to `ea_runs.id` |
| `generation` | `int` | `Integer` | NO | None | ✅ YES | Generation number |
| `chromosome_json` | `dict[str, Any]` | `JSON` | NO | None | NO | Chromosome encoding (JSON) |
| `metrics_json` | `dict[str, Any]` | `JSON` | NO | None | NO | Evaluation metrics (JSON) |
| `fitness` | `float` | `Float` | NO | None | NO | Calculated fitness score |
| `artifacts_json` | `dict[str, Any]` | `JSON` | NO | `{}` | NO | Artifacts (plan_id, worktree_path, etc.) |
| `created_at` | `datetime` | `DateTime` | NO | `datetime.utcnow` | NO | Creation timestamp |

### Indexes

- **Primary Key**: `id`
- **Index**: `run_id` (for querying candidates by run)
- **Index**: `generation` (for querying by generation)

### Methods

- `from_result(...) -> EACandidate`: Class method to create candidate from evaluation result
- `as_dict() -> dict[str, Any]`: Convert model to dictionary (includes ISO-formatted timestamp)

### SQL Schema (Generated)

```sql
CREATE TABLE ea_candidates (
    id VARCHAR(36) PRIMARY KEY,
    run_id VARCHAR(36) NOT NULL,
    generation INTEGER NOT NULL,
    chromosome_json JSON NOT NULL,
    metrics_json JSON NOT NULL,
    fitness REAL NOT NULL,
    artifacts_json JSON NOT NULL DEFAULT '{}',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_ea_candidates_run_id (run_id),
    INDEX idx_ea_candidates_generation (generation)
);
```

### JSON Column Schemas

#### `chromosome_json` Structure:
```json
{
    "planner_style": "surgical" | "comprehensive" | "minimal",
    "n_files_cap": int,
    "test_focus": "auto" | "unit" | "integration" | "none",
    "diff_granularity": "hunk" | "file" | "block",
    "reasoning_depth": int
}
```

#### `metrics_json` Structure:
```json
{
    "tests_passed": int,
    "tests_failed": int,
    "tests_total": int,
    "bench_delta": float,
    "confidence": float,
    "files_touched": int,
    "security_flags": int
}
```

#### `artifacts_json` Structure:
```json
{
    "plan_id": str,
    "worktree_path": str | null,
    "diff_path": str | null,
    "log_path": str | null,
    "error": str | null
}
```

---

## Database Runtime Verification

### Table Creation Method

**Method**: `create_tables()` via `Base.metadata.create_all()`

**Location**: `backend/db/session.py`, lines 33-35

```python
def create_tables(self) -> None:
    """Create all tables."""
    Base.metadata.create_all(self.engine)
```

### Invocation Points

1. **On Application Startup** (`backend/app.py`, line 41):
   ```python
   @asynccontextmanager
   async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
       db_manager = get_db_manager()
       db_manager.create_tables()  # ✅ Called on startup
   ```

2. **On Database Manager Creation** (`backend/db/session.py`, line 51):
   ```python
   def get_db_manager() -> DatabaseManager:
       global _db_manager
       if _db_manager is None:
           _db_manager = DatabaseManager()
           _db_manager.create_tables()  # ✅ Called when manager is first created
       return _db_manager
   ```

3. **In Tests** (`backend/tests/conftest.py`, line 45):
   ```python
   db_manager.create_tables()  # ✅ Called in test setup
   ```

### Database URL

**Location**: `backend/services/config.py`, lines 113-115

```python
@property
def database_url(self) -> str:
    """Get SQLAlchemy database URL."""
    return f"sqlite:///{self.db_path}"
```

**Default**: `sqlite:///.agent/agent.db`

---

## Alembic Migration Status

### Alembic Configuration

**Alembic in dependencies**: ✅ Yes (`pyproject.toml`, line 19: `"alembic>=1.13.0"`)

**Alembic files present**: ❌ **NO**

- ❌ No `alembic.ini` file
- ❌ No `alembic/` directory
- ❌ No migration files

### Conclusion

**Alembic is NOT configured** - The package is installed but not initialized.

**Database management**: Using `Base.metadata.create_all()` via `create_tables()`

**Status**: ✅ **Tables created on startup** - Verified in `app.py` lifespan handler

---

## All Models Summary

### Complete Column Listing by Model

#### MemoryItem (`memory_items`)
- `id`: String(36), PK
- `kind`: String(50), NOT NULL
- `tags`: Text, NOT NULL, default=""
- `content`: JSON, NOT NULL
- `created_at`: DateTime, NOT NULL, default=utcnow
- `pinned`: Boolean, NOT NULL, default=False
- `scope`: String(20), NOT NULL, default="user"
- `ttl_days`: Integer, NOT NULL, default=0

#### VectorChunk (`vector_chunks`)
- `id`: String(36), PK
- `project_hash`: String(64), NOT NULL, indexed
- `path`: Text, NOT NULL
- `line_start`: Integer, NOT NULL
- `line_end`: Integer, NOT NULL
- `sha256`: String(64), NOT NULL
- `language`: String(50), NOT NULL
- `chunk_type`: String(50), NOT NULL
- `faiss_index`: Integer, NOT NULL

#### Task (`tasks`)
- `id`: String(36), PK
- `kind`: String(50), NOT NULL
- `status`: String(20), NOT NULL, default="pending"
- `progress`: Integer, NOT NULL, default=0
- `stage`: String(50), NOT NULL, default=""
- `stats`: JSON, NOT NULL, default={}
- `error`: Text, nullable
- `created_at`: DateTime, NOT NULL, default=utcnow
- `updated_at`: DateTime, NOT NULL, default=utcnow, onupdate=utcnow

#### Symbol (`symbols`)
- `id`: String(36), PK
- `project_hash`: String(64), NOT NULL, indexed
- `name`: String(255), NOT NULL, indexed
- `kind`: String(50), NOT NULL
- `path`: Text, NOT NULL
- `line`: Integer, NOT NULL
- `signature`: Text, nullable

#### Reference (`references`)
- `id`: String(36), PK
- `symbol_id`: String(36), NOT NULL, indexed
- `path`: Text, NOT NULL
- `line`: Integer, NOT NULL

#### Metric (`metrics`)
- `id`: String(36), PK
- `metric_type`: String(50), NOT NULL, indexed
- `value`: Integer, NOT NULL (Note: Float type, but mapped as Integer)
- `metric_metadata`: JSON, NOT NULL, default={}
- `timestamp`: DateTime, NOT NULL, default=utcnow, indexed

#### Plan (`plans`)
- `id`: String(36), PK
- `session_id`: String(36), nullable, indexed
- `summary`: Text, NOT NULL
- `risk_score`: Integer, NOT NULL (Note: Float type, but mapped as Integer)
- `files_json`: JSON, NOT NULL
- `model`: String(100), NOT NULL
- `input_sha`: String(64), NOT NULL
- `created_at`: DateTime, NOT NULL, default=utcnow, indexed

#### EARun (`ea_runs`) ⭐
- See detailed breakdown above

#### EACandidate (`ea_candidates`) ⭐
- See detailed breakdown above

---

## Runtime Verification Checklist

### ✅ Verified

1. **Tables created on startup**: ✅
   - `create_tables()` called in `app.py` lifespan handler
   - `create_tables()` called when `get_db_manager()` first invoked

2. **Alembic NOT present**: ✅
   - No `alembic.ini`
   - No `alembic/` directory
   - Database managed via `Base.metadata.create_all()`

3. **EA tables defined**: ✅
   - `EARun` model exists with correct schema
   - `EACandidate` model exists with correct schema
   - Both models have proper indexes

### ⚠️ Notes

1. **Type Mapping Inconsistencies**:
   - `Metric.value`: Defined as `Mapped[float]` but mapped to `Integer` type
   - `Plan.risk_score`: Defined as `Mapped[float]` but mapped to `Integer` type
   - **Recommendation**: Should use `Float` type for both

2. **No Foreign Key Constraints**:
   - `EACandidate.run_id` references `EARun.id` but no FK constraint defined
   - **Recommendation**: Add foreign key constraint for data integrity

3. **No Cascading Deletes**:
   - If an `EARun` is deleted, `EACandidate` records remain orphaned
   - **Recommendation**: Add cascade delete or explicit cleanup

---

## Recommendations

### High Priority

1. **Fix type mappings**:
   ```python
   # Metric.value should be Float, not Integer
   value: Mapped[float] = mapped_column(Float, nullable=False)
   
   # Plan.risk_score should be Float, not Integer
   risk_score: Mapped[float] = mapped_column(Float, nullable=False)
   ```

2. **Add foreign key constraint**:
   ```python
   run_id: Mapped[str] = mapped_column(
       String(36),
       ForeignKey("ea_runs.id", ondelete="CASCADE"),
       nullable=False,
       index=True
   )
   ```

### Medium Priority

3. **Initialize Alembic** (if migrations are needed):
   ```bash
   alembic init alembic
   alembic revision --autogenerate -m "Initial schema"
   alembic upgrade head
   ```

4. **Add runtime schema verification**:
   - Add a health check endpoint that verifies all expected tables exist
   - Add migration status check if Alembic is added

### Low Priority

5. **Add table documentation**:
   - Document JSON column schemas in model docstrings
   - Add validation for JSON column contents

---

## Summary

### Database Status

- ✅ **9 SQLAlchemy models** defined
- ✅ **EA tables** (`ea_runs`, `ea_candidates`) properly defined
- ✅ **Tables created on startup** via `create_tables()`
- ❌ **Alembic NOT configured** (package installed but not initialized)
- ⚠️ **Type mapping issues** in `Metric` and `Plan` models
- ⚠️ **No foreign key constraints** for data integrity

### EA Models Status

- ✅ **EARun**: 8 columns, proper indexes, datetime tracking
- ✅ **EACandidate**: 8 columns, proper indexes, JSON columns for flexible storage
- ⚠️ **No FK constraint** between `EACandidate.run_id` and `EARun.id`

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

