# Test Scripts Organization Summary

## Overview

All test scripts have been organized into a structured directory layout within the `tests/` directory.

## Directory Structure

```
tests/
├── scripts/
│   ├── ps1/                    # PowerShell test scripts (3 files)
│   │   ├── test_diagnostics.ps1
│   │   ├── test_smoke.ps1
│   │   ├── start_and_test.ps1
│   │   └── README.md
│   └── python/                 # Python test scripts
│       ├── integration/        # Integration tests (13 files)
│       │   ├── test_all_endpoints.py
│       │   ├── test_promote_endpoint.py
│       │   ├── test_chat_performance.py
│       │   ├── test_tool_calling.py
│       │   ├── test_gpu_setup.py
│       │   ├── test_improvement_orchestrator_backend.py
│       │   ├── test_prompt_improver.py
│       │   ├── test_calculator2_api.py
│       │   ├── test_calculator2_automated.py
│       │   ├── test_calculator_chat.py
│       │   ├── test_llm_fix_import_error.py
│       │   ├── test_llm_fix_new_problem.py
│       │   ├── test_llm_fix_new_problem_direct.py
│       │   └── README.md
│       ├── e2e/                # End-to-end tests (20 files)
│       │   ├── test_e2e_validation.py
│       │   ├── test_follow_through_validation.py
│       │   ├── test_frontend_browser.py
│       │   ├── test_frontend_chat.py
│       │   ├── test_frontend_comprehensive.py
│       │   ├── test_frontend_deep_interaction.py
│       │   ├── test_frontend_interactive.py
│       │   ├── test_frontend_live_interaction.py
│       │   ├── test_frontend_calculator_task.py
│       │   ├── test_browser_tool_manual.py
│       │   ├── test_browser_visible.py
│       │   ├── test_calculator_autonomous.py
│       │   ├── test_calculator_build.py
│       │   ├── test_calculator2_task.py
│       │   ├── test_todo_task.py
│       │   ├── test_evolutionary_algorithm.py
│       │   ├── test_ea_promote.py
│       │   ├── test_ea_promote_simple.py
│       │   ├── test_self_improvement_system.py
│       │   ├── test_ux_features.py
│       │   └── README.md
│       └── utils/              # Test utilities (1 file)
│           ├── frontend_test_plan.py
│           └── README.md
├── safety/                     # Safety system tests (6 files)
│   ├── test_coverage_enforcement.py
│   ├── test_critical_file_protection.py
│   ├── test_cycle_limits.py
│   ├── test_emergency_stop.py
│   ├── test_engine_integration_safety.py
│   └── test_resource_limits.py
└── README.md                   # Main test documentation
```

## Statistics

- **Total Test Scripts**: 43 files
  - PowerShell scripts: 3
  - Python integration tests: 13
  - Python E2E tests: 20
  - Test utilities: 1
  - Safety tests: 6

## Organization Principles

1. **By Language**: Scripts are organized by language (PowerShell vs Python)
2. **By Purpose**: Python tests are organized by test type (integration vs e2e)
3. **By Domain**: Safety tests are in their own directory
4. **Shared Utils**: Common utilities are in utils/ subdirectories

## Quick Reference

### PowerShell Tests
```powershell
# Run diagnostics
.\tests\scripts\ps1\test_diagnostics.ps1

# Run smoke tests
.\tests\scripts\ps1\test_smoke.ps1

# Start services and test
.\tests\scripts\ps1\start_and_test.ps1
```

### Python Integration Tests
```bash
# Run all integration tests
python -m pytest tests/scripts/python/integration/

# Run specific test
python tests/scripts/python/integration/test_<name>.py
```

### Python E2E Tests
```bash
# Run all E2E tests
python -m pytest tests/scripts/python/e2e/

# Run specific test
python tests/scripts/python/e2e/test_<name>.py
```

### Safety Tests
```bash
# Run all safety tests
python -m pytest tests/safety/
```

## Migration Notes

All test scripts were moved from the project root to their organized locations:
- PowerShell scripts: `tests/scripts/ps1/`
- Python integration tests: `tests/scripts/python/integration/`
- Python E2E tests: `tests/scripts/python/e2e/`
- Test utilities: `tests/scripts/python/utils/`

## Next Steps

1. Update any references to old test script paths in documentation
2. Update CI/CD workflows to use new test paths
3. Consider adding test discovery scripts for easier test running

