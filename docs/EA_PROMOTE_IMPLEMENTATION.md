# EA Promote Endpoint Implementation

## Summary

The `/ea/promote` endpoint has been implemented to promote EA candidates to isolated branches and optionally create pull requests.

## Implementation

### 1. Service Function: `backend/services/ea_promote.py`

**Function**: `promote_candidate(candidate_id, create_pr=True, pr_title=None, pr_body=None)`

**Process**:
1. Retrieves candidate from database
2. Extracts `plan_id` and `diff_path` from candidate artifacts
3. Gets run config to find `project_root`
4. Creates new isolated worktree (not touching prod tree)
5. Reads diff from `diff_path` or regenerates from `plan_id`
6. Applies diff to promotion worktree
7. Commits changes
8. Optionally creates PR using GitHub API
9. Returns review_id, pr_url, pr_number, worktree_path, branch

**Returns**:
```json
{
  "review_id": "string",
  "pr_url": "string | null",
  "pr_number": "int | null",
  "worktree_path": "string",
  "branch": "string",
  "status": "promoted",
  "candidate_id": "string",
  "run_id": "string",
  "plan_id": "string",
  "fitness": "float",
  "applied_files": ["string"],
  "rejected_hunks": "int",
  "source": "ea_promote",
  "degraded": false
}
```

### 2. Route Handler: `backend/api/routes_ea.py`

**Endpoint**: `POST /ea/promote`

**Request Model**: `EAPromoteRequest`
```python
{
  "candidate_id": "string",  # Required
  "create_pr": bool,          # Default: True
  "pr_title": "string | null",  # Optional
  "pr_body": "string | null"    # Optional
}
```

**Response**: JSON with promotion result (see service function return above)

**Error Handling**:
- 400: Validation error (candidate not found, missing plan_id)
- 404: EA feature disabled
- 500: Internal error (promotion failed)

## Usage

### Example Request

```bash
curl -X POST http://localhost:8000/ea/promote \
  -H "Content-Type: application/json" \
  -d '{
    "candidate_id": "abc123...",
    "create_pr": true,
    "pr_title": "Promote EA candidate",
    "pr_body": "This PR promotes the best candidate from EA run..."
  }'
```

### Example Response

```json
{
  "review_id": "ea_promote_abc",
  "pr_url": "https://github.com/owner/repo/pull/123",
  "pr_number": 123,
  "worktree_path": ".agent/worktrees/promote_abc123",
  "branch": "agent/promote_abc123",
  "status": "promoted",
  "candidate_id": "abc123...",
  "run_id": "def456...",
  "plan_id": "plan_xyz",
  "fitness": 0.75,
  "applied_files": ["file1.py", "file2.py"],
  "rejected_hunks": 0,
  "source": "ea_promote",
  "degraded": false
}
```

## Testing

### Test Script

A test script is available: `test_promote_endpoint.py`

```bash
# Test with run_id (finds best candidate)
python test_promote_endpoint.py --run-id <run_id>

# Test with candidate_id (direct promotion)
python test_promote_endpoint.py --candidate-id <candidate_id>
```

### Verification

The script verifies:
1. ✅ Endpoint exists and responds
2. ✅ Worktree is created and isolated from prod
3. ✅ Branch is correct
4. ✅ PR is created (if requested)
5. ✅ Review ID is returned

## Worktree Isolation

The promotion worktree is created in `.agent/worktrees/promote_<candidate_id>/` which is:
- ✅ Isolated from the production tree
- ✅ Based on the `main` branch
- ✅ Uses a unique branch name: `agent/promote_<candidate_id>`
- ✅ Contains only the promoted candidate's changes

## PR Creation

If `create_pr=True`:
- Pushes branch to remote
- Creates PR using GitHub API
- Returns PR URL and number

If PR creation fails:
- Worktree is still created
- Changes are committed
- Error is logged but not fatal

## Notes

1. **Diff Source**: The service tries to read diff from `diff_path` first. If unavailable, it regenerates diffs from `plan_id`.

2. **Plan ID**: Candidates must have a `plan_id` in their artifacts. Without it, promotion will fail.

3. **Worktree Cleanup**: Promotion worktrees are not automatically cleaned up. They persist until manually removed or cleaned by the worktree manager.

4. **PR Body**: If not provided, a default body is generated with candidate metrics and run info.

## Integration

The endpoint is automatically registered when the EA router is included in `backend/app.py`:

```python
app.include_router(routes_ea.router)  # Includes /ea/promote
```

