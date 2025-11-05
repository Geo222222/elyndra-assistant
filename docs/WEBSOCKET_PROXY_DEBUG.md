# WebSocket Proxy Debugging

## Issue
WebSocket connections to `ws://localhost:3000/ws` are failing with code 1006 (abnormal closure).

## Changes Made

### 1. Enhanced Vite Proxy Configuration
- Added `configure` callback to log proxy events
- This will help debug if Vite is attempting to proxy WebSocket connections

### 2. Fixed WebSocket URL Construction
- Changed from string template to proper `window.location.origin` replacement
- This ensures correct protocol conversion (http → ws)

## Testing Steps

1. **Check backend is running**:
   - `http://localhost:8787/health` should return 200 OK

2. **Check Vite proxy logs**:
   - Look for "WebSocket proxy request:" messages in Vite dev server output
   - Look for "WebSocket proxy error:" messages

3. **Check browser console**:
   - Should see "Attempting WebSocket connection to: ws://localhost:3000/ws"
   - Should see connection status messages

## If Still Failing

The issue might be:
1. Backend not actually running on 8787
2. Vite dev server not picking up config changes (needs restart)
3. Browser cache (try hard refresh Ctrl+Shift+R)
4. FastAPI WebSocket endpoint issue

## Alternative: Direct Connection

If Vite proxy doesn't work, we can try:
- Connecting directly to `ws://localhost:8787/ws` (bypassing proxy)
- But this requires CORS changes on backend

