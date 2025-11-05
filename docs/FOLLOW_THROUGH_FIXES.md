# Follow-Through Action Fixes - Implementation Guide

## Critical Fixes Required (Must Fix Now)

### 1. Project Deletion - Add WebSocket Broadcast
**File**: `backend/api/routes_project.py:354-430`

**Current Code**:
```python
@router.delete("/{project_id}")
async def delete_project(project_id: str) -> JSONResponse:
    # ... deletion logic ...
    # Remove from active/completed projects
    # NO WebSocket broadcast
    return JSONResponse(...)
```

**Fix**:
```python
@router.delete("/{project_id}")
async def delete_project(project_id: str) -> JSONResponse:
    # ... existing deletion logic ...
    
    # Add WebSocket broadcast after deletion
    from backend.services.events import get_broadcaster
    broadcaster = get_broadcaster()
    await broadcaster.broadcast(
        "general",
        "project:deleted",
        {
            "project_id": project_id,
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    return JSONResponse(...)
```

**Frontend Fix** (`frontend-react/src/components/panels/ProjectsPanel.tsx`):
```typescript
// In WebSocket listener (around line 83-102)
ws.onmessage = (event) => {
  try {
    const message = JSON.parse(event.data);
    if (message.type === 'project:deleted') {
      // Remove from projects list
      setProjects(prev => prev.filter(p => p.project_id !== message.data.project_id));
      // Clear selected if deleted project was selected
      if (selectedProject === message.data.project_id) {
        setSelectedProject(null);
        setProjectFiles(prev => {
          const updated = { ...prev };
          delete updated[message.data.project_id];
          return updated;
        });
        setExpandedPhases(prev => {
          const updated = { ...prev };
          delete updated[message.data.project_id];
          return updated;
        });
      }
    }
    // ... existing handlers ...
  }
}
```

---

### 2. Chat Session Deletion - Add WebSocket Broadcast
**File**: `backend/api/routes_chat.py:404-435`

**Current Code**:
```python
@router.delete("/sessions/{session_id}")
async def delete_chat_session(session_id: str) -> JSONResponse:
    # ... deletion logic ...
    # NO WebSocket broadcast
    return JSONResponse(...)
```

**Fix**:
```python
@router.delete("/sessions/{session_id}")
async def delete_chat_session(session_id: str) -> JSONResponse:
    # ... existing deletion logic ...
    
    # Add WebSocket broadcast
    from backend.services.events import get_broadcaster
    broadcaster = get_broadcaster()
    
    # Broadcast to session-specific channel
    await broadcaster.broadcast(
        f"chat_{session_id}",
        "chat:session_deleted",
        {
            "session_id": session_id,
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    # Also broadcast to general channel
    await broadcaster.broadcast(
        "general",
        "chat:session_deleted",
        {
            "session_id": session_id,
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    return JSONResponse(...)
```

**Frontend Fix** (`frontend-react/src/components/panels/ChatPanel.tsx`):
```typescript
// In WebSocket message handler (around line 123-200)
case 'chat:session_deleted':
  // If current session was deleted, clear messages
  if (message.data.session_id === sessionId) {
    clearMessages();
  }
  // Remove from chat sessions list
  setChatSessions(prev => prev.filter(s => s.id !== message.data.session_id));
  break;
```

---

### 3. Chat History Clear-All - Add WebSocket Broadcast
**File**: `backend/api/routes_chat.py:435-464`

**Current Code**:
```python
@router.delete("/clear-all")
async def clear_all_chat_history() -> JSONResponse:
    # ... deletion logic ...
    # NO WebSocket broadcast
    return JSONResponse(...)
```

**Fix**:
```python
@router.delete("/clear-all")
async def clear_all_chat_history() -> JSONResponse:
    # ... existing deletion logic ...
    
    # Add WebSocket broadcast
    from backend.services.events import get_broadcaster
    broadcaster = get_broadcaster()
    await broadcaster.broadcast(
        "general",
        "chat:history_cleared",
        {
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    return JSONResponse(...)
```

**Frontend Fix** (`frontend-react/src/components/panels/ChatPanel.tsx`):
```typescript
case 'chat:history_cleared':
  clearMessages();
  setChatSessions([]);
  break;
```

---

### 4. Project Clear-All - Add WebSocket Broadcast
**File**: `backend/api/routes_project.py:273-351`

**Current Code**:
```python
@router.delete("/clear-all")
async def clear_all_projects() -> JSONResponse:
    # ... deletion logic ...
    # NO WebSocket broadcast
    return JSONResponse(...)
```

**Fix**:
```python
@router.delete("/clear-all")
async def clear_all_projects() -> JSONResponse:
    # ... existing deletion logic ...
    
    # Add WebSocket broadcast
    from backend.services.events import get_broadcaster
    broadcaster = get_broadcaster()
    await broadcaster.broadcast(
        "general",
        "project:all_cleared",
        {
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    return JSONResponse(...)
```

**Frontend Fix** (`frontend-react/src/components/panels/ProjectsPanel.tsx`):
```typescript
case 'project:all_cleared':
  setProjects([]);
  setSelectedProject(null);
  setProjectFiles({});
  setExpandedPhases({});
  break;
```

---

### 5. Project Creation - Add WebSocket Broadcast
**File**: `backend/services/project_orchestrator.py:start_project()` (around line 140-180)

**Current Code**:
```python
async def start_project(self, goal: str, project_type: str | None = None) -> str:
    # ... creation logic ...
    # NO WebSocket broadcast for creation
    # Only broadcasts phase updates
```

**Fix**:
```python
async def start_project(self, goal: str, project_type: str | None = None) -> str:
    # ... existing creation logic ...
    
    # After project creation, broadcast creation event
    await self._broadcast_update(
        project_id,
        "project:created",
        {
            "project_id": project_id,
            "goal": execution.goal.description,
            "status": "active",
            "project_root": execution.project_root,
            "timestamp": datetime.utcnow().isoformat(),
        }
    )
    
    return project_id
```

**Frontend Fix** (`frontend-react/src/components/panels/ProjectsPanel.tsx`):
```typescript
case 'project:created':
  // Refresh projects list to show new project
  fetchProjects();
  break;
```

---

### 6. Project Deletion - Frontend State Cleanup
**File**: `frontend-react/src/components/panels/ProjectsPanel.tsx` (find delete handler)

**Current Code**:
```typescript
// After DELETE /api/project/{project_id}
// Only calls fetchProjects() - doesn't clear selected state
```

**Fix**:
```typescript
const handleDeleteProject = async (projectId: string) => {
  const confirmed = await confirmDialog.open({
    title: 'Delete Project',
    message: `Are you sure you want to delete project ${projectId}?`,
    type: 'danger',
  });
  
  if (!confirmed) return;
  
  try {
    const response = await fetch(`/api/project/${projectId}`, {
      method: 'DELETE',
    });
    
    if (response.ok) {
      // Clear selected if deleted project was selected
      if (selectedProject === projectId) {
        setSelectedProject(null);
        setProjectFiles(prev => {
          const updated = { ...prev };
          delete updated[projectId];
          return updated;
        });
        setExpandedPhases(prev => {
          const updated = { ...prev };
          delete updated[projectId];
          return updated;
        });
      }
      
      // Refresh projects list
      fetchProjects();
      
      toast.success('Project deleted successfully');
    }
  } catch (error) {
    toast.error('Failed to delete project');
  }
};
```

---

### 7. Task Completion - Frontend Cleanup
**File**: `frontend-react/src/App.tsx` or task component

**Current Code**:
```typescript
// WebSocket message handler
case 'task:complete':
  // No cleanup logic
  break;
```

**Fix**:
```typescript
case 'task:complete':
  const taskId = message.data.task_id;
  
  // Update task state
  // Remove from running tasks
  // Clean up WebSocket subscriptions
  // Update UI state
  
  // For file indexing tasks
  if (message.data.result?.files) {
    const { filesState, completeIndexing } = useStore.getState();
    completeIndexing(taskId, message.data.result);
  }
  
  break;
```

---

### 8. File Indexing Complete - Update File List
**File**: `frontend-react/src/store/index.ts:1353-1371`

**Current Code**:
```typescript
completeIndexing: (taskId: string, result?: any) => {
  // Updates state but doesn't update file list
}
```

**Fix**:
```typescript
completeIndexing: (taskId: string, result?: any) => {
  set((state) => {
    if (state.filesState.indexing?.taskId === taskId) {
      return {
        filesState: {
          ...state.filesState,
          loading: false,
          list: result?.files || state.filesState.list, // Update file list
          indexing: {
            ...state.filesState.indexing,
            stage: 'completed',
            progress: 1,
            stats: result || state.filesState.indexing.stats,
          },
        },
      };
    }
    return state;
  });
}
```

---

### 9. Project Phase Complete - Real-Time UI Update
**File**: `frontend-react/src/components/panels/ProjectsPanel.tsx`

**Current Code**:
```typescript
// WebSocket listener
if (message.type && message.type.startsWith('project:')) {
  fetchProjects(); // Only refreshes entire list
}
```

**Fix**:
```typescript
ws.onmessage = (event) => {
  try {
    const message = JSON.parse(event.data);
    
    if (message.type === 'project:phase_complete' || message.type === 'project:phase_started') {
      const projectId = message.data.project_id;
      const phase = message.data.phase;
      
      // Update specific project's phase data
      setProjects(prev => prev.map(p => 
        p.project_id === projectId
          ? {
              ...p,
              phases: {
                ...p.phases,
                [phase]: {
                  name: phase,
                  status: message.type === 'project:phase_complete' ? 'complete' : 'in_progress',
                  progress: message.data.progress || (message.type === 'project:phase_complete' ? 1.0 : 0.0),
                  message: message.data.message,
                  outputs: message.data.outputs || {},
                }
              }
            }
          : p
      ));
    } else if (message.type && message.type.startsWith('project:')) {
      fetchProjects(); // Fallback for other events
    }
  }
}
```

---

### 10. File Creation in Project - Index Refresh
**File**: `frontend-react/src/components/panels/FilesPanel.tsx`

**Current Code**:
```typescript
// No listener for project:file_created event
```

**Fix**:
```typescript
// Add WebSocket listener in FilesPanel
useEffect(() => {
  const wsUrl = window.location.origin.replace(/^http/, 'ws') + '/ws';
  const ws = new WebSocket(wsUrl);
  
  ws.onmessage = (event) => {
    try {
      const message = JSON.parse(event.data);
      
      if (message.type === 'project:file_created') {
        const projectRoot = message.data.project_root || message.data.file_path?.split('/')[0];
        
        // If this file is in the current project, refresh index
        if (projectRoot && projectRoot === projectRoot) {
          indexPath(projectRoot);
        }
      }
    } catch (e) {
      // Ignore parse errors
    }
  };
  
  return () => ws.close();
}, [projectRoot, indexPath]);
```

---

## Implementation Summary

### Backend Changes Required
1. **`backend/api/routes_project.py`**:
   - Add WebSocket broadcast to `delete_project()` (line 354)
   - Add WebSocket broadcast to `clear_all_projects()` (line 273)

2. **`backend/api/routes_chat.py`**:
   - Add WebSocket broadcast to `delete_chat_session()` (line 404)
   - Add WebSocket broadcast to `clear_all_chat_history()` (line 435)

3. **`backend/services/project_orchestrator.py`**:
   - Add WebSocket broadcast to `start_project()` (after line 153)

### Frontend Changes Required
1. **`frontend-react/src/components/panels/ProjectsPanel.tsx`**:
   - Add WebSocket listeners for `project:deleted`, `project:created`, `project:all_cleared`
   - Add state cleanup in delete handler
   - Add real-time phase updates from WebSocket events

2. **`frontend-react/src/components/panels/ChatPanel.tsx`**:
   - Add WebSocket listeners for `chat:session_deleted`, `chat:history_cleared`
   - Add state cleanup handlers

3. **`frontend-react/src/components/panels/FilesPanel.tsx`**:
   - Add WebSocket listener for `project:file_created`
   - Add auto-refresh logic

4. **`frontend-react/src/store/index.ts`**:
   - Update `completeIndexing` to update file list from result
   - Add cleanup handlers for task completion

5. **`frontend-react/src/App.tsx`**:
   - Add WebSocket handler for `task:complete` with cleanup logic

---

## Testing Checklist

After implementing fixes:

- [ ] Delete project → Frontend automatically removes from list
- [ ] Delete project → Selected project cleared if deleted
- [ ] Delete chat session → Messages cleared automatically
- [ ] Clear chat history → All messages cleared automatically
- [ ] Clear all projects → Projects list cleared automatically
- [ ] Create project → Appears in list automatically
- [ ] Project phase completes → Phase updates in real-time
- [ ] File created in project → File list refreshes automatically
- [ ] Task completes → State cleaned up automatically

---

**Estimated Time**: 4-6 hours for critical fixes
**Impact**: High - Fixes major UX issues and state inconsistencies

