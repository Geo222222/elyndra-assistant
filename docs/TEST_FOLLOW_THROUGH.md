# Follow-Through Acceptance Tests

## Quick End-to-End Test Script

Run these tests manually or integrate into your test suite.

### Prerequisites

1. Backend running on `http://localhost:8787`
2. Frontend running on `http://localhost:3000`
3. WebSocket connection active

### Test A: Project Deletion Chain

```bash
# 1. Create a test project via chat
curl -X POST http://localhost:8787/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "create a simple python calculator project", "session_id": "test-session"}'

# 2. Note the project_id from response or Projects panel

# 3. Delete the project
curl -X DELETE http://localhost:8787/api/project/{project_id}

# 4. Verify:
#    - Backend logs show "project:deleted" broadcast
#    - Frontend ProjectsPanel immediately removes project from list
#    - If project was selected, selectedProject is null
#    - projectFiles and expandedPhases are cleared
#    - No full refresh needed (WebSocket handles it)
```

### Test B: Project Clear-All Chain

```bash
# 1. Clear all projects
curl -X DELETE http://localhost:8787/api/project/clear-all

# 2. Verify:
#    - Backend logs show "project:all_cleared" broadcast
#    - Frontend ProjectsPanel immediately resets:
#      - projects = []
#      - selectedProject = null
#      - projectFiles = {}
#      - expandedPhases = {}
```

### Test C: Project Creation

```bash
# 1. Create project via chat
curl -X POST http://localhost:8787/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "start a python todo app project", "session_id": "test-session"}'

# 2. Verify:
#    - Backend logs show "project:created" broadcast
#    - Frontend ProjectsPanel refreshes list
#    - New project appears in list
```

### Test D: Chat Cleanup

```bash
# 1. Create a chat session with messages
curl -X POST http://localhost:8787/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "hello", "session_id": "test-session-2"}'

# 2. Delete the session
curl -X DELETE http://localhost:8787/api/chat/sessions/test-session-2

# 3. Verify:
#    - Backend logs show "chat:session_deleted" broadcasts (session + general)
#    - If active session was deleted, messages clear
#    - Session removed from chat sessions list

# 4. Clear all chat history
curl -X DELETE http://localhost:8787/api/chat/clear-all

# 5. Verify:
#    - Backend logs show "chat:history_cleared" broadcast
#    - All messages cleared
#    - All sessions cleared
```

### Test E: File Indexing

```bash
# 1. Index a project path
curl -X POST http://localhost:8787/api/files/index \
  -H "Content-Type: application/json" \
  -d '{"path": "projects/test-project", "include": [], "exclude": []}'

# 2. Wait for task:complete WebSocket event

# 3. Verify:
#    - result.files contains file list
#    - Frontend store.completeIndexing() updates filesState.list
#    - FilesPanel shows new files
```

### Test F: WebSocket Robustness

```bash
# 1. Open browser DevTools Network tab
# 2. Filter by "ws" to see WebSocket connections
# 3. Verify:
#    - Only one WebSocket connection per component (no duplicates)
#    - Connections close on component unmount
#    - Reconnect doesn't cause duplicate handlers
#    - Console shows proper error logging for malformed messages
```

## Manual UI Testing

### Projects Panel

1. **Delete Project**:
   - Select a project
   - Click "Delete Project"
   - Confirm deletion
   - ✅ Project immediately disappears (no refresh needed)
   - ✅ Selected project cleared
   - ✅ No stale data in projectFiles or expandedPhases

2. **Clear All Projects**:
   - Click "Clear All" (if available)
   - ✅ All projects immediately disappear
   - ✅ All state reset

3. **Create Project**:
   - Create project via chat
   - ✅ Project appears in list automatically
   - ✅ No manual refresh needed

4. **Phase Updates**:
   - Watch a project execute phases
   - ✅ Phase updates appear in real-time
   - ✅ No full list refresh (targeted updates)

### Chat Panel

1. **Delete Session**:
   - Create a chat session
   - Delete it via API or UI
   - ✅ If active session, messages clear
   - ✅ Session removed from list

2. **Clear History**:
   - Clear all chat history
   - ✅ All messages cleared
   - ✅ All sessions cleared

### Files Panel

1. **File Creation**:
   - Create files in a project
   - ✅ FilesPanel automatically refreshes
   - ✅ New files appear without manual refresh

2. **Indexing Complete**:
   - Index a project path
   - ✅ File list updates automatically
   - ✅ No stale file list

## Automated Test Script

Create a test file `test_follow_through.py`:

```python
import pytest
import requests
import websocket
import json
import time

BASE_URL = "http://localhost:8787"
WS_URL = "ws://localhost:8787/ws"

def test_project_deletion_chain():
    """Test complete project deletion chain."""
    # 1. Create project
    # 2. Delete project
    # 3. Verify WebSocket event
    # 4. Verify frontend state
    pass

def test_chat_cleanup_chain():
    """Test chat session deletion chain."""
    # 1. Create session with messages
    # 2. Delete session
    # 3. Verify WebSocket events
    # 4. Verify frontend state
    pass

# ... etc
```

## Expected Results

All tests should pass with:
- ✅ Immediate UI updates (no manual refresh)
- ✅ Complete state cleanup
- ✅ No stale data
- ✅ Proper error handling
- ✅ No memory leaks

