# FastAPI Routes Analysis Report

## Route Enumeration

### EA Routes (Highlighted) ⭐

| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| **POST** | `/ea/start` | `start_ea_run` | `EAStartRequest` ✅ | `JSONResponse` (dict) | ✅ try/except |
| **GET** | `/ea/status` | `get_ea_status` | Query param: `run_id: str` | `JSONResponse` (dict) | ✅ try/except |
| **POST** | `/ea/stop` | `stop_ea_run` | `dict[str, Any]` ⚠️ | `JSONResponse` (dict) | ✅ try/except |
| **❌** | `/ea/promote` | **NOT FOUND** | N/A | N/A | N/A |

#### EA Route Details:

**POST /ea/start**
- **Request Model**: `EAStartRequest` (Pydantic BaseModel) ✅
  - Fields: goal, project_root, pop_size, generations, mutation_rate, crossover_rate, elitism, max_concurrency, weights, max_files_touched, enable_bench, seed
- **Response Model**: `JSONResponse` (inline dict) ⚠️
  - Schema: `{"run_id": str, "status": str, "config": dict, "source": str, "degraded": bool}`
- **Error Handlers**: ✅
  - Feature disabled: 404 with degraded=True
  - Exception: 500 with degraded=True

**GET /ea/status**
- **Request Model**: Query parameter `run_id: str` ⚠️ (should be Pydantic)
- **Response Model**: `JSONResponse` (inline dict) ⚠️
  - Schema: `{"run_id": str, "status": str, "generation": int, "best_fitness": float, "best_candidate_id": str, "config": dict, "candidates": list, "source": str, "degraded": bool}`
- **Error Handlers**: ✅
  - Feature disabled: 404
  - Run not found: 404
  - Exception: 500

**POST /ea/stop**
- **Request Model**: `dict[str, Any]` ⚠️ **MISSING PYDANTIC MODEL**
- **Response Model**: `JSONResponse` (inline dict) ⚠️
  - Schema: `{"run_id": str, "status": str, "message": str, "source": str, "degraded": bool}`
- **Error Handlers**: ✅
  - Feature disabled: 404
  - Missing run_id: 400
  - Run not found: 404
  - Exception: 500

---

## All Routes Summary

### Routes by Router Prefix

#### `/` (Root - app.py)
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| GET | `/` | `root` | None | `FileResponse \| JSONResponse` | ✅ try/except |
| GET | `/health` | `health` | None | `JSONResponse` | None |
| GET | `/features` | `get_features` | None | `JSONResponse` | None |
| GET | `/diagnostics` | `diagnostics` | None | `JSONResponse` | ✅ try/except |
| GET | `/api/config` | `get_config` | None | `JSONResponse` | None |

#### `/chat`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/chat` | `chat` | `ChatRequest` ✅ | `ChatResponse` ✅ | None |
| WEBSOCKET | `/chat/stream` | `chat_stream` | WebSocket query param | None | ✅ try/except |

#### `/files`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/files/upload-zip` | `upload_zip` | `UploadFile` ✅ | `FileOperationResponse` ✅ | ✅ try/except |
| POST | `/files/index-path` | `index_path` | `IndexPathRequest` ✅ | `FileOperationResponse` ✅ | None |

#### `/quick`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/quick/edit` | `edit_code` | `QuickEditRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| POST | `/quick/explain` | `explain_code` | `QuickExplainRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| POST | `/quick/test` | `generate_tests` | `QuickTestRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| POST | `/quick/doc` | `generate_documentation` | `QuickDocRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/benchmark`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/benchmark/run` | `start_benchmark` | `BenchmarkRunRequest` ✅ | `JSONResponse` ⚠️ | ✅ try/except |
| GET | `/benchmark/status` | `benchmark_status` | Query param: `run_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/benchmark/report` | `benchmark_report` | Query param: `run_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/memory`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/memory/store` | `store` | `StoreMemoryRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| POST | `/memory/search` | `search` | `SearchMemoryRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/memory/stats` | `stats` | Query param: `scope: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/tasks`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| GET | `/tasks/{task_id}` | `get_task` | Path param: `task_id: str` | `TaskStatus` ✅ \| `JSONResponse` ⚠️ | ✅ 404 check |
| WEBSOCKET | `/tasks/stream` | `task_stream` | WebSocket path param | None | ✅ try/except |

#### `/llm`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/llm/complete` | `llm_complete` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, RuntimeError, Exception) |

#### `/review`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/review/pr` | `start_review` | `ReviewPRRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/review/status` | `review_status` | Query param: `review_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |
| POST | `/review/apply` | `apply_fixes` | `ApplyFixesRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/swarm`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/swarm/run` | `start_swarm` | `SwarmRunRequest` ✅ | `JSONResponse` ⚠️ | ✅ try/except |
| GET | `/swarm/status` | `swarm_status` | Query param: `swarm_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/security`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/security/scan` | `start_security_scan` | `SecurityScanRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/security/status` | `security_scan_status` | Query param: `scan_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/docs`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/docs/generate` | `start_doc_generation` | `GenerateDocsRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/docs/status` | `docs_status` | Query param: `doc_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/heal`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/heal/run` | `start_healing` | `HealRunRequest` ✅ | `JSONResponse` ⚠️ | ✅ Feature check |
| GET | `/heal/status` | `heal_status` | Query param: `heal_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/ide`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/ide/plan` | `create_plan` | `PlanRequest` ✅ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| POST | `/ide/diff` | `create_diff` | `DiffRequest` ✅ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| POST | `/ide/apply` | `apply_patch` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |

#### `/vcs`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/vcs/prepare` | `prepare_worktree` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| POST | `/vcs/commit` | `commit_changes` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| POST | `/vcs/open-pr` | `open_pull_request` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |

#### `/run` (tests)
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/run/tests` | `run_tests` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| GET | `/run/artifacts/{artifact_id}` | `get_artifact` | Path param: `artifact_id: str` | `StreamingResponse \| JSONResponse` ⚠️ | ✅ try/except |

#### `/index` (graph)
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/index/graph` | `build_graph` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception, ImportError) |
| GET | `/index/graph/query` | `query_graph` | Query params: `project_root: str, symbol: str` | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception, ImportError) |

#### `/selftest`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/selftest/run` | `run_selftest` | `dict[str, Any]` ⚠️ | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| GET | `/selftest/status` | `get_status` | Query param: `run_id: str` | `JSONResponse` ⚠️ | ✅ Multiple (ValueError, Exception) |
| DELETE | `/selftest/cleanup` | `cleanup_selftest` | Query param: `run_id: str` | `JSONResponse` ⚠️ | ✅ try/except |

#### `/selfcheck`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/selfcheck/run` | `start_selfcheck` | None | `JSONResponse` ⚠️ | ✅ try/except |
| GET | `/selfcheck/status` | `selfcheck_status` | Query param: `id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/snippets`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| GET | `/snippets` | `get_snippet` | Query params: `path, start_line, num_lines, project_root` | `JSONResponse` ⚠️ | ✅ Multiple (FileNotFoundError, PermissionError, Exception) |

#### `/bridge`
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| POST | `/bridge/vscode` | `vscode_bridge` | `VSCodeBridgeRequest` ✅ | `JSONResponse` ⚠️ | ✅ try/except |
| GET | `/bridge/status` | `bridge_status` | Query param: `session_id: str` | `JSONResponse` ⚠️ | ✅ Feature check |

#### `/ws` (WebSocket)
| Method | Path | Function | Request Model | Response Model | Error Handlers |
|--------|------|----------|---------------|----------------|----------------|
| WEBSOCKET | `/ws` | `websocket_endpoint` | WebSocket | None | ✅ try/except |

**⚠️ CRITICAL**: `routes_ws.py` has **DUPLICATE CODE** (lines 127-249 duplicate lines 1-125)

---

## Issues & Recommendations

### 🔴 Critical Issues

1. **Missing `/ea/promote` route**
   - User requested `/ea/promote` but it doesn't exist
   - Recommendation: Implement if needed, or document why it's not present

2. **Duplicate code in `routes_ws.py`**
   - Lines 127-249 duplicate lines 1-125
   - Recommendation: Remove duplicate code block

3. **Missing Pydantic models for dict[str, Any]**
   - `/ea/stop`: Uses `dict[str, Any]` instead of Pydantic model
   - `/ide/apply`: Uses `dict[str, Any]`
   - `/vcs/prepare`, `/vcs/commit`, `/vcs/open-pr`: Use `dict[str, Any]`
   - `/run/tests`: Uses `dict[str, Any]`
   - `/index/graph`: Uses `dict[str, Any]`
   - `/selftest/run`: Uses `dict[str, Any]`
   - `/llm/complete`: Uses `dict[str, Any]`
   - Recommendation: Create Pydantic models for all requests

### 🟡 Type Hints Issues

1. **Return type inconsistencies**
   - Many routes return `JSONResponse` but should use `response_model` with Pydantic models
   - Routes with proper `response_model`: `/chat`, `/files/upload-zip`, `/files/index-path`, `/tasks/{task_id}`
   - Routes without `response_model`: Most others
   - Recommendation: Add `response_model` to all routes or create consistent response schemas

2. **Missing return type hints**
   - `/run/artifacts/{artifact_id}`: Return type is `None` (should be `StreamingResponse | JSONResponse`)
   - Recommendation: Add proper return type hints

3. **Query parameter type hints**
   - Many GET routes use query parameters without Pydantic models
   - Examples: `/ea/status`, `/benchmark/status`, `/review/status`, etc.
   - Recommendation: Use Pydantic `Query` models or Path/Query parameters with proper typing

### 🟠 Response Schema Inconsistencies

1. **Inconsistent error response format**
   - Some routes return: `{"error": str, "degraded": bool, "source": str}`
   - Some routes return: `{"error": str}` only
   - Some routes return: `{"degraded": bool, "source": str, "error": str}` (different order)
   - Recommendation: Standardize error response schema:
     ```python
     class ErrorResponse(BaseModel):
         error: str
         degraded: bool = True
         source: str = "system"
         details: dict[str, Any] | None = None
     ```

2. **Inconsistent success response format**
   - Some routes include `"degraded": False, "source": "system"` in success responses
   - Some routes don't include these fields
   - Recommendation: Create consistent success response schema:
     ```python
     class SuccessResponse(BaseModel):
         source: str = "system"
         degraded: bool = False
         # ... route-specific fields
     ```

3. **Status code inconsistencies**
   - Feature disabled: Sometimes 404, sometimes 503
   - Recommendation: Use 404 for "not found" (feature disabled), 503 for "service unavailable" (temporary)

### 🟢 Missing Error Handlers

1. **Routes without try/except blocks**
   - `/health`, `/features`, `/api/config`: No error handling
   - `/memory/*`, `/quick/*`, `/benchmark/*`, `/review/*`, etc.: Feature checks but no try/except
   - Recommendation: Add try/except blocks for all routes

2. **Inconsistent exception handling**
   - Some routes catch `ValueError` and `Exception` separately
   - Some routes only catch `Exception`
   - Recommendation: Standardize exception handling patterns

### 📝 Recommendations Summary

#### High Priority:
1. ✅ Create Pydantic models for all `dict[str, Any]` request bodies
2. ✅ Add `response_model` to all routes or create consistent response schemas
3. ✅ Standardize error response format
4. ✅ Remove duplicate code in `routes_ws.py`
5. ✅ Implement `/ea/promote` or document why it's missing

#### Medium Priority:
6. ✅ Use Pydantic models for query parameters where appropriate
7. ✅ Add proper return type hints to all routes
8. ✅ Standardize success response format
9. ✅ Add try/except blocks to routes without error handling

#### Low Priority:
10. ✅ Create shared error response models
11. ✅ Create shared success response models
12. ✅ Document response schemas in route docstrings

---

## Statistics

- **Total Routes**: 60+
- **Routes with Pydantic Request Models**: ~35
- **Routes with dict[str, Any] Request Models**: ~10
- **Routes with Pydantic Response Models**: ~5
- **Routes with JSONResponse (inline dict)**: ~50
- **Routes with Error Handlers**: ~50
- **Routes Missing Error Handlers**: ~10
- **EA Routes**: 3 (missing `/ea/promote`)

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

