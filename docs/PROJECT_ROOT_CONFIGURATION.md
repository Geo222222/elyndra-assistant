# Project Root Configuration ✅

## Issue
The AI assistant couldn't see your directory because no project root was configured. The chat was using `window.location.pathname` which is the browser URL path (like "/"), not a filesystem path.

## Solution
Added project root configuration UI to the ChatPanel.

## How It Works

### Frontend
- **Project Root Input**: Click "Set Project Root" button in the chat header
- **Persistent Storage**: Project root is saved to `localStorage` (persists across browser sessions)
- **Visual Indicator**: Shows current project root in the header, or "Set Project Root" if not configured

### Backend
- **Context Parameter**: Chat messages now include `project_root` in the context
- **Tool Execution**: Tools like `list_directory`, `read_file` use this project root to access files
- **Validation**: Backend validates the path exists before allowing tool execution

## Setting Your Project Root

**For your workspace:**
```
C:\Users\epinn\Documents\dev\hi hi
```

**Steps:**
1. Open the Chat panel
2. Look for "Set Project Root" in the header (next to connection status)
3. Click it to open the input field
4. Enter: `C:\Users\epinn\Documents\dev\hi hi`
5. Press Enter or click the checkmark (✓)
6. The project root is now saved and will be used for all chat messages

## What This Enables

Once set, the AI assistant can:
- ✅ List directories using `list_directory`
- ✅ Read files using `read_file`
- ✅ Search code using `search_code`
- ✅ Use vector search for semantic queries
- ✅ Access all files in your project

## Alternative: Use Backend Default

If you don't set a project root:
- The backend will use the current working directory (where the backend server is running)
- For your setup, that would be `C:\Users\epinn\Documents\dev\hi hi` (the workspace root)
- But it's better to explicitly set it so it's clear to both you and the AI

---

**Now you can ask "can you see my directory?" and it should actually list it!** 🚀

