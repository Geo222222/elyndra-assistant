# End-to-End Testing Guide

## System Status

✅ **Backend**: Starting on `http://127.0.0.1:8787`  
✅ **Frontend**: Starting on `http://localhost:5173` (or similar)

---

## Testing Checklist

### 1. **Health Check**
- [ ] Backend health endpoint responds
- [ ] Feature flags include `improver`

### 2. **Frontend Load**
- [ ] Frontend loads without errors
- [ ] Sidebar shows "Self-Improve" navigation item
- [ ] Clicking "Self-Improve" loads the panel

### 3. **API Endpoints**
- [ ] `/improver/status` returns status
- [ ] `/improver/dashboard` loads data (may be empty)
- [ ] `/improver/champions` returns list
- [ ] `/improver/approvals` returns list

### 4. **Improvement Cycle**
- [ ] Can start a cycle without errors
- [ ] Cycle shows progress/status
- [ ] Cycle completes or shows appropriate error

### 5. **UI Components**
- [ ] Summary cards display correctly
- [ ] Cycle controls work
- [ ] Champions list displays (if any)
- [ ] Challengers list displays (if any)
- [ ] Approvals list displays (if any)

### 6. **WebSocket Events**
- [ ] Real-time updates (if cycle running)
- [ ] Events display correctly

---

## Common Issues to Check

1. **Feature Flag**: Is `FEATURE_IMPROVER=true` in `.env`?
2. **CORS**: Frontend can reach backend?
3. **404 Errors**: Endpoints return 404 if feature disabled
4. **Type Errors**: Frontend TypeScript compilation?
5. **Empty States**: Dashboard may be empty initially (normal)

---

## What to Report

When you find issues, please report:

1. **What you were trying to do**
2. **What you expected to happen**
3. **What actually happened**
4. **Any error messages** (console, network tab, terminal)
5. **Steps to reproduce**

---

## Quick Test Sequence

1. Open frontend: `http://localhost:5173`
2. Click "Self-Improve" in sidebar
3. Check dashboard loads (may be empty - that's OK)
4. Try starting a cycle (may need tool name)
5. Check browser console for errors
6. Check network tab for API calls

---

## Ready for Testing!

Let me know what's not working and I'll fix it immediately! 🚀

