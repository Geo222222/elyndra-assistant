================================================================================
ENDPOINT TEST REPORT
================================================================================

Test Results:
  - Passed: 55
  - Failed: 0
  - Skipped: 0
  - Exit Code: 0

System Health:
  - Database: OK
  - Dependencies: OK

No issues detected!

================================================================================
Full output:
================================================================================

============================= test session starts =============================
platform win32 -- Python 3.13.2, pytest-8.4.1, pluggy-1.5.0 -- C:\Users\epinn\miniconda3\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.13.2', 'Platform': 'Windows-11-10.0.26100-SP0', 'Packages': {'pytest': '8.4.1', 'pluggy': '1.5.0'}, 'Plugins': {'anyio': '3.7.1', 'dash': '3.2.0', 'hydra-core': '1.3.2', 'langsmith': '0.4.21', 'asyncio': '0.26.0', 'cov': '6.2.1', 'html': '4.1.1', 'json-report': '1.5.0', 'metadata': '3.1.1', 'xdist': '3.8.0', 'requests-mock': '1.12.1'}}
rootdir: C:\Users\epinn\Documents\dev\hi hi
configfile: pyproject.toml
plugins: anyio-3.7.1, dash-3.2.0, hydra-core-1.3.2, langsmith-0.4.21, asyncio-0.26.0, cov-6.2.1, html-4.1.1, json-report-1.5.0, metadata-3.1.1, xdist-3.8.0, requests-mock-1.12.1
asyncio: mode=Mode.AUTO, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collecting ... collected 54 items

backend/tests/test_all_endpoints.py::TestRootEndpoints::test_root_endpoint PASSED [  1%]
backend/tests/test_all_endpoints.py::TestRootEndpoints::test_health_endpoint PASSED [  3%]
backend/tests/test_all_endpoints.py::TestRootEndpoints::test_features_endpoint PASSED [  5%]
backend/tests/test_all_endpoints.py::TestRootEndpoints::test_diagnostics_endpoint PASSED [  7%]
backend/tests/test_all_endpoints.py::TestRootEndpoints::test_config_endpoint PASSED [  9%]
backend/tests/test_all_endpoints.py::TestChatEndpoints::test_chat_post PASSED [ 11%]
backend/tests/test_all_endpoints.py::TestFileEndpoints::test_index_path PASSED [ 12%]
backend/tests/test_all_endpoints.py::TestFileEndpoints::test_upload_zip_invalid PASSED [ 14%]
backend/tests/test_all_endpoints.py::TestTaskEndpoints::test_get_task_not_found PASSED [ 16%]
backend/tests/test_all_endpoints.py::TestMemoryEndpoints::test_memory_store PASSED [ 18%]
backend/tests/test_all_endpoints.py::TestMemoryEndpoints::test_memory_search PASSED [ 20%]
backend/tests/test_all_endpoints.py::TestMemoryEndpoints::test_memory_stats PASSED [ 22%]
backend/tests/test_all_endpoints.py::TestLLMEndpoints::test_llm_complete PASSED [ 24%]
backend/tests/test_all_endpoints.py::TestLLMEndpoints::test_llm_complete_invalid PASSED [ 25%]
backend/tests/test_all_endpoints.py::TestIDEEndpoints::test_ide_plan PASSED [ 27%]
backend/tests/test_all_endpoints.py::TestIDEEndpoints::test_ide_diff PASSED [ 29%]
backend/tests/test_all_endpoints.py::TestVCSEndpoints::test_vcs_prepare PASSED [ 31%]
backend/tests/test_all_endpoints.py::TestVCSEndpoints::test_vcs_commit PASSED [ 33%]
backend/tests/test_all_endpoints.py::TestTestEndpoints::test_run_tests PASSED [ 35%]
backend/tests/test_all_endpoints.py::TestGraphEndpoints::test_build_graph PASSED [ 37%]
backend/tests/test_all_endpoints.py::TestGraphEndpoints::test_query_graph PASSED [ 38%]
backend/tests/test_all_endpoints.py::TestSelftestEndpoints::test_run_selftest PASSED [ 40%]
backend/tests/test_all_endpoints.py::TestEAEndpoints::test_ea_start PASSED [ 42%]
backend/tests/test_all_endpoints.py::TestEAEndpoints::test_ea_status_not_found PASSED [ 44%]
backend/tests/test_all_endpoints.py::TestEAEndpoints::test_ea_stop PASSED [ 46%]
backend/tests/test_all_endpoints.py::TestComposerEndpoints::test_composer_session PASSED [ 48%]
backend/tests/test_all_endpoints.py::TestHealEndpoints::test_heal_run PASSED [ 50%]
backend/tests/test_all_endpoints.py::TestSnippetEndpoints::test_get_snippet PASSED [ 51%]
backend/tests/test_all_endpoints.py::TestSnippetEndpoints::test_get_snippet_not_found PASSED [ 53%]
backend/tests/test_all_endpoints.py::TestQuickEndpoints::test_quick_edit PASSED [ 55%]
backend/tests/test_all_endpoints.py::TestQuickEndpoints::test_quick_explain PASSED [ 57%]
backend/tests/test_all_endpoints.py::TestQuickEndpoints::test_quick_test PASSED [ 59%]
backend/tests/test_all_endpoints.py::TestQuickEndpoints::test_quick_doc PASSED [ 61%]
backend/tests/test_all_endpoints.py::TestBenchmarkEndpoints::test_benchmark_run PASSED [ 62%]
backend/tests/test_all_endpoints.py::TestBenchmarkEndpoints::test_benchmark_status_not_found PASSED [ 64%]
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_run PASSED [ 66%]
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_status_not_found PASSED [ 68%]
backend/tests/test_all_endpoints.py::TestSwarmEndpoints::test_swarm_run PASSED [ 70%]
backend/tests/test_all_endpoints.py::TestSwarmEndpoints::test_swarm_status_not_found PASSED [ 72%]
backend/tests/test_all_endpoints.py::TestReviewEndpoints::test_review_pr PASSED [ 74%]
backend/tests/test_all_endpoints.py::TestReviewEndpoints::test_review_status_not_found PASSED [ 75%]
backend/tests/test_all_endpoints.py::TestDocsEndpoints::test_docs_generate PASSED [ 77%]
backend/tests/test_all_endpoints.py::TestDocsEndpoints::test_docs_status_not_found PASSED [ 79%]
backend/tests/test_all_endpoints.py::TestSecurityEndpoints::test_security_scan PASSED [ 81%]
backend/tests/test_all_endpoints.py::TestSecurityEndpoints::test_security_status_not_found PASSED [ 83%]
backend/tests/test_all_endpoints.py::TestBridgeEndpoints::test_bridge_vscode PASSED [ 85%]
backend/tests/test_all_endpoints.py::TestBridgeEndpoints::test_bridge_status PASSED [ 87%]
backend/tests/test_all_endpoints.py::TestWebSocketEndpoints::test_websocket_connection PASSED [ 88%]
backend/tests/test_all_endpoints.py::TestWebSocketEndpoints::test_chat_websocket_connection PASSED [ 90%]
backend/tests/test_all_endpoints.py::TestErrorHandling::test_invalid_json PASSED [ 92%]
backend/tests/test_all_endpoints.py::TestErrorHandling::test_missing_required_fields PASSED [ 94%]
backend/tests/test_all_endpoints.py::TestErrorHandling::test_invalid_path_parameters PASSED [ 96%]
backend/tests/test_all_endpoints.py::TestEndToEndOrchestration::test_file_to_task_flow PASSED [ 98%]
backend/tests/test_all_endpoints.py::TestEndToEndOrchestration::test_snippet_to_quick_edit_flow PASSED [100%]

============================== warnings summary ===============================
..\..\..\miniconda3\Lib\site-packages\pydantic\_internal\_config.py:323
  C:\Users\epinn\miniconda3\Lib\site-packages\pydantic\_internal\_config.py:323: PydanticDeprecatedSince20: Support for class-based `config` is deprecated, use ConfigDict instead. Deprecated in Pydantic V2.0 to be removed in V3.0. See Pydantic V2 Migration Guide at https://errors.pydantic.dev/2.11/migration/
    warnings.warn(DEPRECATION_MESSAGE, DeprecationWarning)

backend/tests/test_all_endpoints.py: 102 warnings
  C:\Users\epinn\Documents\dev\hi hi\backend\services\logging.py:16: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    "timestamp": datetime.utcnow().isoformat() + "Z",

backend/tests/test_all_endpoints.py: 17 warnings
  C:\Users\epinn\miniconda3\Lib\site-packages\sqlalchemy\sql\schema.py:3624: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    return util.wrap_callable(lambda ctx: fn(), fn)  # type: ignore

backend/tests/test_all_endpoints.py::TestFileEndpoints::test_index_path
backend/tests/test_all_endpoints.py::TestEndToEndOrchestration::test_file_to_task_flow
  C:\Users\epinn\Documents\dev\hi hi\backend\agent\tasks\runner.py:187: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    task.updated_at = datetime.utcnow()

backend/tests/test_all_endpoints.py::TestFileEndpoints::test_index_path
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_run
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_run
backend/tests/test_all_endpoints.py::TestEndToEndOrchestration::test_file_to_task_flow
  C:\Users\epinn\Documents\dev\hi hi\backend\services\security.py:164: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    "timestamp": datetime.utcnow().isoformat() + "Z",

backend/tests/test_all_endpoints.py::TestFileEndpoints::test_index_path
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_run
backend/tests/test_all_endpoints.py::TestSelfcheckEndpoints::test_selfcheck_run
backend/tests/test_all_endpoints.py::TestEndToEndOrchestration::test_file_to_task_flow
  C:\Users\epinn\Documents\dev\hi hi\backend\services\security.py:177: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    audit_file = settings.audit_dir / f"audit_{datetime.utcnow().strftime('%Y%m%d')}.jsonl"

backend/tests/test_all_endpoints.py::TestIDEEndpoints::test_ide_diff
  C:\Users\epinn\Documents\dev\hi hi\backend\api\routes_ide.py:152: PydanticDeprecatedSince20: The `dict` method is deprecated; use `model_dump` instead. Deprecated in Pydantic V2.0 to be removed in V3.0. See Pydantic V2 Migration Guide at https://errors.pydantic.dev/2.11/migration/
    project_root = request.dict().get("project_root", "")

backend/tests/test_all_endpoints.py::TestSelftestEndpoints::test_run_selftest
  C:\Users\epinn\Documents\dev\hi hi\backend\services\selftest.py:266: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    created_at=datetime.utcnow(),

backend/tests/test_all_endpoints.py::TestSelftestEndpoints::test_run_selftest
  C:\Users\epinn\Documents\dev\hi hi\backend\services\selftest.py:267: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    updated_at=datetime.utcnow(),

backend/tests/test_all_endpoints.py::TestComposerEndpoints::test_composer_session
backend/tests/test_all_endpoints.py::TestComposerEndpoints::test_composer_session
  C:\Users\epinn\miniconda3\Lib\site-packages\pydantic\main.py:253: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    validated_self = self.__pydantic_validator__.validate_python(data, self_instance=self)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
--------------------------------- JSON report ---------------------------------
report saved to: test_results.json
=============================== tests coverage ================================
_______________ coverage: platform win32, python 3.13.2-final-0 _______________

Name                                   Stmts   Miss  Cover   Missing
--------------------------------------------------------------------
backend\__init__.py                        1      0   100%
backend\agent\__init__.py                  0      0   100%
backend\agent\composer.py                133     90    32%   57, 68-71, 92-97, 112-160, 175-186, 206-239, 260, 269-271, 275-277, 282-319, 323-348, 352-371
backend\agent\core.py                    152    128    16%   29-33, 41, 45-46, 50, 54-61, 69-71, 76-152, 165-168, 204-439, 449-451
backend\agent\core_llm.py                235    194    17%   37-138, 165-169, 173, 191, 201-375, 403-556
backend\agent\ea\__init__.py               5      0   100%
backend\agent\ea\engine.py               219     79    64%   39, 110, 114-117, 136-137, 164-179, 216-220, 263-281, 285-391, 432-436, 461-463, 545-546
backend\agent\ea\fitness.py               29     16    45%   26-27, 51-88, 101, 115, 130
backend\agent\ea\ops.py                   66     23    65%   30-33, 75-93, 119-135, 152, 173
backend\agent\ea\schemas.py               94     11    88%   70, 105-106, 108-109, 114-115, 128-129, 162, 196
backend\agent\memory\__init__.py           0      0   100%
backend\agent\memory\schema.py            14     14     0%   3-33
backend\agent\memory\store.py             99     78    21%   24, 36-57, 61-65, 75-92, 96-111, 115-131, 135-145, 149-161, 171-173
backend\agent\schemas\__init__.py          0      0   100%
backend\agent\schemas\chat.py             17      0   100%
backend\agent\schemas\composer.py         42      0   100%
backend\agent\schemas\files.py             8      0   100%
backend\agent\schemas\memory.py           28     28     0%   3-50
backend\agent\schemas\plan.py             27      0   100%
backend\agent\schemas\tasks.py            15      0   100%
backend\agent\tasks\__init__.py            0      0   100%
backend\agent\tasks\jobs.py               32     19    41%   35, 47-49, 66-107
backend\agent\tasks\runner.py             81     21    74%   91-110, 130-147, 150-157, 160-167, 202-213
backend\agent\tools\__init__.py            0      0   100%
backend\agent\tools\code_search.py        70     52    26%   31-35, 48-50, 80-139, 163-165, 187-219
backend\agent\tools\diagnostics.py        58     45    22%   23-39, 49-71, 84-109, 119-136, 141-155
backend\agent\tools\fs_reader.py         107     56    48%   34-39, 67-70, 74-76, 79-81, 87-89, 96-105, 114-126, 130-157, 190, 193, 205-213, 237, 246
backend\agent\tools\memory_kv.py          37     29    22%   32-42, 61-99, 112-135
backend\agent\tools\vector_index.py      172     97    44%   37-43, 56-58, 83, 91-98, 102-104, 157-174, 185-197, 201-225, 248-285, 289-313, 326-393
backend\agent\tools\zip_ingest.py         57     43    25%   29-33, 54-115, 125-130
backend\agents\__init__.py                 2      0   100%
backend\agents\base.py                    36      6    83%   76-86, 103
backend\agents\docwriter.py               14      0   100%
backend\agents\planner.py                 15      0   100%
backend\agents\reviewer.py                14      0   100%
backend\agents\runner.py                  14      0   100%
backend\agents\security.py                14      0   100%
backend\agents\tester.py                  14      0   100%
backend\api\__init__.py                    0      0   100%
backend\api\routes_benchmark.py           43     12    72%   38, 49, 55, 83, 91, 103-116
backend\api\routes_bridge.py              34     11    68%   41-77, 101
backend\api\routes_chat.py                49      7    86%   92-102, 106-107
backend\api\routes_composer.py           114     85    25%   35, 45, 69-82, 103-142, 163-214, 235-288, 309-346, 367-418, 439-454
backend\api\routes_docs.py                29      4    86%   36, 44, 59, 67
backend\api\routes_ea.py                 110     34    69%   63, 123-125, 141, 159-167, 184-186, 202, 211, 218-221, 236-239, 256-258, 283-311
backend\api\routes_files.py               42     17    60%   41-70, 90, 96
backend\api\routes_graph.py               54     21    61%   30, 43-44, 56, 63-66, 78-79, 118, 131-132, 143-148, 151-152, 175-188
backend\api\routes_heal.py                30      9    70%   39, 47, 59-72
backend\api\routes_ide.py                 71     44    38%   31-104, 129, 139, 154, 166, 186-188, 214-298
backend\api\routes_llm.py                 36     10    72%   38, 60-61, 74-91, 95-96, 117-120
backend\api\routes_memory.py              46      6    87%   46, 59, 74, 87, 102, 110
backend\api\routes_quick.py               62      8    87%   60, 75, 88, 102, 115, 129, 142, 157
backend\api\routes_review.py              41     11    73%   41, 51, 64, 72, 84-97
backend\api\routes_security.py            29      4    86%   37, 45, 60, 68
backend\api\routes_selfcheck.py           27      6    78%   26, 43-45, 61, 69
backend\api\routes_selftest.py            63     33    48%   43, 54, 64, 74, 127-140, 161-192, 213-239
backend\api\routes_snippets.py            22      6    73%   38, 67-74
backend\api\routes_swarm.py               31      6    81%   34, 52-54, 70, 78
backend\api\routes_tasks.py               37     20    46%   48-86
backend\api\routes_tests.py               41     18    56%   34, 48, 61, 86-88, 109-146
backend\api\routes_vcs.py                 71     33    54%   35, 50, 62, 74-76, 104, 119, 131, 143-145, 171-227
backend\api\routes_ws.py                 154    101    34%   29-124, 176-180, 183-184, 202-204, 207, 211-225, 235-242, 246-247
backend\app.py                            80     16    80%   37-52, 117-118, 126-127, 190-192
backend\db\__init__.py                     0      0   100%
backend\db\models.py                      98      2    98%   132, 180
backend\db\session.py                     27      4    85%   57-61
backend\services\__init__.py               0      0   100%
backend\services\benchmark.py            224     96    57%   42, 102-104, 137-139, 156-161, 173-184, 191-231, 239-255, 268, 308-309, 313-343, 347-352, 368, 408, 429-431, 436-473
backend\services\code_graph.py           224    163    27%   11-13, 72-74, 89-135, 154-190, 200-234, 244-262, 268-325, 331-372, 378-403, 409-434, 440-481, 491-522, 526-535, 545-547, 560
backend\services\code_reviewer.py         83     33    60%   34, 79-111, 180-182, 190, 202-214, 228-261
backend\services\config.py                93      2    98%   131-132
backend\services\dag_planner.py          214    214     0%   3-571
backend\services\diagnostics.py          145     60    59%   54, 82, 95-97, 109-113, 116-120, 124-125, 133-134, 161-188, 235-237, 242-244, 249-251, 256-258, 263-264, 269-270, 276-280
backend\services\differ.py                61     42    31%   38, 41, 49-109, 130-181
backend\services\doc_generator.py         53     13    75%   34, 40, 86, 108, 168-170, 178, 190-202
backend\services\ea_promote.py            96     96     0%   3-213
backend\services\embeddings.py            38      7    82%   28, 40, 45, 66-69
backend\services\events.py                78     29    63%   32, 37-39, 43, 47, 51, 55, 69-76, 82, 86, 91-96, 124-128, 152-153, 164-165
backend\services\json_bridge.py           99     88    11%   27-58, 76-114, 127-154, 167-205, 219-230, 244-254
backend\services\llm.py                  271    221    18%   21-23, 40-46, 71, 92, 100-102, 112-169, 179-238, 246-248, 258-316, 326-385, 414, 426-431, 451-546, 560, 563, 568, 578, 599-647
backend\services\logging.py               23      1    96%   28
backend\services\memory_longterm.py      119     39    67%   57-64, 72-73, 120-122, 144-173, 221, 235-237, 261, 276-278, 286, 298-300
backend\services\mentions.py             112     75    33%   39-56, 68-70, 89-97, 108-121, 130-161, 170-194
backend\services\patcher.py              166    134    19%   42, 66-146, 172-236, 244-275, 281-337, 346-350, 354-359, 369-371
backend\services\planner.py               94     52    45%   46, 49, 54, 62-64, 126-233, 257-272
backend\services\prompts.py                9      3    67%   94, 117, 133
backend\services\quick_edit.py            80     25    69%   37, 44, 74-93, 131, 138, 167, 204, 211, 250-257, 297, 304, 323-334, 351
backend\services\security.py              66     17    74%   43-45, 68-69, 74-75, 84-88, 106-108, 156, 161, 181-182, 192
backend\services\security_scanner.py      54     13    76%   34, 40, 90, 106, 167-169, 177, 189-201
backend\services\self_healer.py           57     19    67%   34, 70, 97, 131, 176-178, 183-210
backend\services\selfcheck.py             98     31    68%   31, 70-77, 83-84, 130-136, 139-148, 202-217, 225, 237-252
backend\services\selftest.py             222    149    33%   244, 282-354, 360-407, 411-431, 437-456, 460-477, 481-505, 509-530, 534-552, 556-565, 569-573, 585-594, 618-642
backend\services\snippets.py              57     19    67%   71, 77-79, 95-100, 124-133
backend\services\swarm.py                 99     17    83%   90, 100, 127, 170-180, 202-203, 220, 235, 247-259
backend\services\test_runner.py          171    126    26%   63, 71-137, 142-161, 170-221, 239-281, 299-335, 353-396, 409-412
backend\services\worktree.py             112     70    38%   49, 54, 62-93, 116, 123-164, 188-257, 261, 265-281, 287
--------------------------------------------------------------------
TOTAL                                   6580   3411    48%
Coverage HTML written to dir htmlcov
====================== 54 passed, 135 warnings in 43.22s ======================
