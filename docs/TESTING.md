# Testing Documentation

Comprehensive testing guide for Agent App.

## Test Structure

```
backend/tests/
├── __init__.py
├── test_chat.py              # Chat API tests
├── test_files.py             # File operations tests
├── test_memory.py            # Memory management tests
├── test_tasks.py             # Task runner tests
├── test_fs_reader.py         # Filesystem tool tests
├── test_zip_ingest.py        # ZIP ingestion tests
├── test_vector_index.py      # Vector indexing tests
├── test_code_search.py       # Code search tests
├── test_security.py          # Security and path validation tests
└── e2e/
    ├── __init__.py
    └── test_ingest_and_query.py  # End-to-end tests
```

## Running Tests

### All Tests

```bash
pytest
```

### With Coverage

```bash
pytest --cov=backend --cov-report=html --cov-report=term-missing
```

View coverage report:
```bash
# Open htmlcov/index.html in browser
```

### Specific Test File

```bash
pytest backend/tests/test_chat.py
```

### Specific Test Function

```bash
pytest backend/tests/test_chat.py::test_chat_endpoint
```

### Verbose Output

```bash
pytest -v
```

### Show Print Statements

```bash
pytest -s
```

### Stop on First Failure

```bash
pytest -x
```

## Type Checking

```bash
mypy backend/
```

Expected output:
```
Success: no issues found in X source files
```

## Linting

```bash
ruff check backend/
```

Expected output:
```
All checks passed!
```

## Code Formatting

```bash
black backend/ --check
```

To auto-format:
```bash
black backend/
```

## Test Categories

### Unit Tests

Test individual functions and classes in isolation.

**Example: Path Validation**
```python
def test_validate_path_success():
    project_root = Path("/home/user/project")
    result = validate_path(project_root, "src/main.py")
    assert result == project_root / "src/main.py"

def test_validate_path_traversal():
    project_root = Path("/home/user/project")
    with pytest.raises(SecurityError):
        validate_path(project_root, "../../../etc/passwd")
```

### API Tests

Test REST and WebSocket endpoints.

**Example: Chat Endpoint**
```python
async def test_chat_endpoint(client):
    response = await client.post("/chat", json={
        "message": "Hello",
        "capabilities": {"fs_read": False, "index_code": False},
        "context": {"project_root": None, "memory_keys": []}
    })
    assert response.status_code == 200
    data = response.json()
    assert "session_id" in data
    assert "message_id" in data
```

### Integration Tests

Test multiple components working together.

**Example: File Indexing**
```python
async def test_index_and_search():
    # Create test project
    project_root = create_test_project()
    
    # Index project
    task_id = await index_workspace(project_root)
    
    # Wait for completion
    await wait_for_task(task_id)
    
    # Search indexed content
    results = await search_code(project_root, "TODO")
    
    assert len(results) > 0
```

### E2E Tests

Test complete user workflows.

**Example: ZIP Upload and Query**
```python
async def test_zip_upload_and_query():
    # Upload ZIP
    with open("test_project.zip", "rb") as f:
        response = await client.post("/files/upload-zip", files={"file": f})
    
    task_id = response.json()["task_id"]
    
    # Wait for indexing
    await wait_for_task(task_id)
    
    # Query via chat
    ws = await connect_websocket("/chat/stream")
    await ws.send_json({
        "message": "Find all TODO comments",
        "capabilities": {"fs_read": True, "index_code": True},
        "context": {"project_root": None, "memory_keys": []}
    })
    
    # Collect events
    events = []
    async for event in ws:
        events.append(event)
        if event["type"] == "final":
            break
    
    # Verify tool was used
    assert any(e["type"] == "tool_start" and e["tool"] == "find_todos" for e in events)
```

## Windows-Specific Tests

### Long Path Handling

```python
def test_long_path_support():
    # Create path > 260 characters
    long_path = Path("C:\\") / ("a" * 300)
    result = handle_windows_long_path(long_path)
    
    if sys.platform == "win32":
        assert str(result).startswith("\\\\?\\")
    else:
        assert result == long_path
```

### File Locking Retry

```python
async def test_file_locking_retry():
    # Create locked file
    with open("test_file.txt", "w") as f:
        f.write("test content")
    
    # Lock file (simulate antivirus)
    with open("test_file.txt", "r") as locked_file:
        # Try to read with retry
        result = await read_file_with_retry(
            project_root=Path("."),
            file_path="test_file.txt",
            max_retries=3
        )
    
    assert result.content == "test content"
```

### UNC Path Support

```python
def test_unc_path_validation():
    if sys.platform != "win32":
        pytest.skip("Windows-only test")
    
    project_root = Path("\\\\server\\share\\project")
    result = validate_path(project_root, "src/main.py")
    
    assert result == Path("\\\\server\\share\\project\\src\\main.py")
```

## Expected Test Outputs

### Successful Run

```
================================ test session starts =================================
platform win32 -- Python 3.11.0, pytest-7.4.3, pluggy-1.3.0
rootdir: C:\Users\epinn\Documents\dev\agent-app
plugins: asyncio-0.21.1, cov-4.1.0
collected 47 items

backend/tests/test_chat.py ........                                           [ 17%]
backend/tests/test_files.py ......                                            [ 29%]
backend/tests/test_memory.py .....                                            [ 40%]
backend/tests/test_tasks.py ....                                              [ 48%]
backend/tests/test_fs_reader.py .......                                       [ 63%]
backend/tests/test_zip_ingest.py .....                                        [ 74%]
backend/tests/test_vector_index.py ......                                     [ 87%]
backend/tests/test_code_search.py ....                                        [ 95%]
backend/tests/e2e/test_ingest_and_query.py ..                                 [100%]

================================ 47 passed in 12.34s =================================
```

### Coverage Report

```
Name                                    Stmts   Miss  Cover   Missing
---------------------------------------------------------------------
backend/__init__.py                         1      0   100%
backend/agent/core.py                     156     12    92%   45-48, 123-126
backend/agent/tools/fs_reader.py           89      5    94%   67-69
backend/agent/tools/vector_index.py       234     18    92%   156-162, 245-251
backend/services/security.py               67      3    95%   89-91
backend/api/routes_chat.py                 45      2    96%   78-79
...
---------------------------------------------------------------------
TOTAL                                    1847    142    92%
```

## Test Fixtures

### Database Fixture

```python
@pytest.fixture
def db():
    """Create test database."""
    db_manager = get_db_manager()
    db_manager.create_tables()
    yield db_manager
    # Cleanup
    if Path(".agent/agent.db").exists():
        Path(".agent/agent.db").unlink()
```

### Test Project Fixture

```python
@pytest.fixture
def test_project(tmp_path):
    """Create test project structure."""
    project = tmp_path / "test_project"
    project.mkdir()
    
    # Create test files
    (project / "main.py").write_text("def main():\n    # TODO: implement\n    pass\n")
    (project / "utils.py").write_text("def helper():\n    return 42\n")
    
    yield project
    
    # Cleanup handled by tmp_path
```

### WebSocket Client Fixture

```python
@pytest.fixture
async def ws_client():
    """Create WebSocket test client."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client
```

## Mocking

### Mock Embeddings Provider

```python
@pytest.fixture
def mock_embeddings(monkeypatch):
    """Mock embeddings for faster tests."""
    class MockEmbeddings:
        embedding_dim = 384
        
        def embed_texts(self, texts):
            return np.random.rand(len(texts), 384)
        
        def embed_query(self, query):
            return np.random.rand(384)
    
    monkeypatch.setattr("backend.services.embeddings._embeddings_provider", MockEmbeddings())
```

### Mock File System

```python
@pytest.fixture
def mock_fs(monkeypatch, tmp_path):
    """Mock filesystem operations."""
    def mock_read_file(path):
        return "mocked content"
    
    monkeypatch.setattr("backend.agent.tools.fs_reader.read_file_with_retry", mock_read_file)
```

## Performance Tests

### Indexing Performance

```python
def test_indexing_performance(benchmark, test_project):
    """Benchmark indexing performance."""
    index = VectorIndex(test_project)
    
    result = benchmark(
        lambda: asyncio.run(index.index_project())
    )
    
    # Should index 1000 files in < 60 seconds
    assert result < 60.0
```

### Search Performance

```python
def test_search_performance(benchmark, indexed_project):
    """Benchmark search performance."""
    index = VectorIndex(indexed_project)
    
    result = benchmark(
        lambda: asyncio.run(index.search("TODO"))
    )
    
    # Should search in < 100ms
    assert result < 0.1
```

## Continuous Integration

See `.github/workflows/ci.yml` for CI configuration.

### GitHub Actions Workflow

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python-version: ['3.11', '3.12']
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}
      
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"
      
      - name: Run tests
        run: pytest --cov=backend --cov-report=xml
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.xml
      
      - name: Type check
        run: mypy backend/
      
      - name: Lint
        run: ruff check backend/
```

## Troubleshooting

### Tests Hang

- Check for unclosed WebSocket connections
- Ensure async fixtures are properly cleaned up
- Use `pytest -v -s` to see where it hangs

### Import Errors

```bash
# Install package in editable mode
pip install -e .
```

### Database Locked

```bash
# Remove test database
rm .agent/agent.db
```

### Windows Path Issues

```bash
# Enable long path support (requires admin)
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```

## Coverage Goals

- **Overall**: >80%
- **Core Agent**: >90%
- **Tools**: >85%
- **API Routes**: >90%
- **Services**: >85%

## Test Maintenance

### Adding New Tests

1. Create test file in `backend/tests/`
2. Follow naming convention: `test_*.py`
3. Use descriptive test names: `test_<feature>_<scenario>`
4. Add docstrings explaining what is tested
5. Use fixtures for common setup
6. Clean up resources in teardown

### Updating Tests

1. Run tests before changes
2. Update tests alongside code changes
3. Ensure all tests pass
4. Update coverage if needed
5. Document breaking changes

## Manual Testing Checklist

### Startup Test

- [ ] Run `.\scripts\dev_up.ps1` (Windows) or `./scripts/dev_up.sh` (Unix)
- [ ] Browser opens to `http://127.0.0.1:8787`
- [ ] WebSocket connects successfully
- [ ] No errors in console

### ZIP Ingest Test

- [ ] Upload ZIP of Python repository
- [ ] Task stream shows progress
- [ ] Index completes with summary
- [ ] No errors or degraded flags

### Query Test

- [ ] Send message: "List the top 5 files with the most TODO comments"
- [ ] Agent emits `tool_start` for `code_search`
- [ ] Agent emits at least 3 `proposed_snippet` events
- [ ] Final response is coherent
- [ ] All tool events include `source: "file"`

### Windows FS Access Test

- [ ] Toggle "Allow local file access" ON
- [ ] Enter `project_root`: `C:\Users\epinn\Documents\dev\market-scanner`
- [ ] Send message: "Summarize the main.py file"
- [ ] Agent reads actual file
- [ ] Audit log contains file read event

### Memory Persistence Test

- [ ] Create memory item: "Project uses FastAPI and FAISS"
- [ ] Pin the item
- [ ] Restart backend
- [ ] Verify memory item still exists and is pinned
- [ ] Delete item and verify removal

## Support

For testing questions:
- GitHub Issues: [Create an issue](https://github.com/yourusername/agent-app/issues)
- Documentation: [README.md](README.md), [API.md](API.md)

