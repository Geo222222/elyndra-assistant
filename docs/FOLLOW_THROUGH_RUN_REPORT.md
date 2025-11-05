# Follow-Through Run Report

Generated: 2025-11-05T01:50:00.620762+00:00

## Test Results

| Test | Status | Events Seen | State Deltas | Latency | Manual Refresh |
|------|--------|-------------|--------------|---------|----------------|
| C | **FAIL** | none | none | 24.74s | Yes |
| | Error: project:created event not received within 15s | | | | |
| A | **FAIL** | none | none | 9.07s | Yes |
| | Error: Failed to get project ID | | | | |
| B | **FAIL** | project:all_cleared | none | 4.05s | Yes |
| | Error: 'charmap' codec can't encode character '\u2713' in position 1: character maps to <undefined> | | | | |
| D | **FAIL** | none | none | 10.10s | Yes |
| | Error: chat:session_deleted event not received or wrong session_id | | | | |
| E | SKIP | none | none | 0s | No |
| F | **FAIL** | none | none | 0.00s | Yes |
| | Error: 'charmap' codec can't encode character '\u2713' in position 1: character maps to <undefined> | | | | |

## Summary

- **Total Tests**: 6
- **Passed**: 0
- **Failed**: 5
- **Skipped**: 1

## Critical Events Validation

- [MISSING] `project:deleted`: 0 occurrence(s)
- [OK] `project:all_cleared`: 1 occurrence(s)
- [MISSING] `project:created`: 0 occurrence(s)
- [OK] `chat:session_deleted`: 1 occurrence(s)
- [MISSING] `chat:history_cleared`: 0 occurrence(s)
- [MISSING] `task:complete`: 0 occurrence(s)
