# Proxy Configuration Fix ✅

## Issue Found

The Vite dev server was configured to proxy to port **8000**, but the backend runs on port **8787**.

## Fixes Applied

### 1. ✅ Updated Vite Proxy Configuration

**File**: `frontend-react/vite.config.ts`

**Changes**:
- `/api` proxy: `http://localhost:8000` → `http://localhost:8787`
- `/ws` proxy: `ws://localhost:8000` → `ws://localhost:8787`
- Added `/chat` proxy for chat WebSocket
- Added `/selfcheck` proxy
- Added `/improver` proxy

### 2. ✅ Updated WebSocket URLs to Use Relative Paths

**Files Updated**:
- `frontend-react/src/App.tsx`: Uses relative WebSocket URL (`/ws`)
- `frontend-react/src/components/panels/ChatPanel.tsx`: Uses relative WebSocket URL (`/chat/stream`)

**Why**: Relative URLs work with Vite's proxy automatically.

### 3. ✅ Updated API Base URL

**File**: `frontend-react/src/lib/api.ts`

**Change**: API base URL now uses relative path (empty string), which works with Vite's proxy.

### 4. ✅ Updated Hardcoded Fetch URLs

**File**: `frontend-react/src/components/DiffViewer.tsx`

**Changes**: Hardcoded URLs now use relative paths (`/api/...`).

---

## Next Steps

**IMPORTANT**: The Vite dev server needs to be **restarted** for proxy changes to take effect!

1. **Stop the current dev server** (Ctrl+C in terminal)
2. **Restart it**: `npm run dev`
3. **Refresh browser** (hard refresh: Ctrl+Shift+R)

---

## Expected Result

After restarting:
- ✅ WebSocket connections should work through proxy
- ✅ API calls should work through proxy
- ✅ Connection status should show "Connected"
- ✅ Chat should be able to send messages

---

**Please restart the frontend dev server now!** 🚀

