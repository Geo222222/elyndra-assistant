# Diff/Patch Viewer Component Report

## Overview

This report documents existing diff viewer components and provides a minimal read-only diff previewer for EA candidates.

---

## 1. Existing Diff Viewer Component

### Location: `frontend-react/src/components/panels/DiffsPanel.tsx`

### Component: `DiffsPanel`

### Props

The `DiffsPanel` component does **not accept props**. It uses Zustand store:

```typescript
export function DiffsPanel() {
  const { theme, diffState, plansState, generateDiff, prepareWorktree, applyDiff, resetDiffs } =
    useStore();
  // ...
}
```

### Usage

**Store-Based**: 
- Uses `diffState` from Zustand store
- Reads `diffState.diffs` (Record<string, string>) - object with file paths as keys and diff text as values
- Uses `diffState.worktree`, `diffState.apply`, `diffState.loading`, `diffState.error`

**Rendering**:
- Uses Monaco Editor's `DiffEditor` component
- Parses unified diff format to extract original/modified versions
- Side-by-side diff view
- File list sidebar for multiple diffs

### Features

1. **Full Panel Component** - Complete diff workflow panel
2. **Monaco DiffEditor** - Uses `@monaco-editor/react` with `DiffEditor`
3. **Diff Parsing** - Custom `parseDiff()` function to extract original/modified from unified diff
4. **File Selection** - Sidebar with file list when multiple diffs present
5. **Apply Functionality** - Can generate, prepare worktree, and apply diffs
6. **Not Reusable** - Tightly coupled to store and full diff workflow

### Example Usage

```typescript
// Used in Layout.tsx router
case 'diffs':
  return <DiffsPanel />;

// Store structure required:
diffState: {
  diffs: Record<string, string>;  // { "file.py": "--- a/file.py\n+++ b/file.py\n..." }
  worktree?: { path: string; branch: string };
  apply?: { applied: string[]; rejected: Array<{...}> };
  loading: boolean;
  error?: string;
  degraded?: boolean;
}
```

### Limitations

1. **Not Reusable** - Can't be used in other contexts (e.g., EA panel)
2. **Requires Full Store Setup** - Needs `diffState` with all properties
3. **Heavy Dependencies** - Monaco Editor is large
4. **Workflow-Coupled** - Designed for generate/prepare/apply workflow

---

## 2. EA Artifact Structure

### Candidate Artifacts (from `/ea/status`)

EA candidates include an `artifacts` field:

```typescript
interface EACandidate {
  id: string;
  generation: number;
  fitness: number;
  metrics: { ... };
  chromosome: { ... };
  artifacts: {
    plan_id?: string;
    worktree_path?: string;
    diff_path?: string;  // ← Path to diff file
    log_path?: string;
    error?: string;
  };
}
```

### EA Status Response

```typescript
{
  run_id: string;
  status: string;
  generation: number;
  best_fitness: number | null;
  best_candidate_id: string | null;
  config: any;
  candidates: EACandidate[];  // Each has artifacts.diff_path
  source: string;
  degraded: boolean;
}
```

---

## 3. New Minimal Read-Only Diff Previewer

### Location: `frontend-react/src/components/DiffViewer.tsx`

### Component: `DiffViewer`

### Props

```typescript
interface DiffViewerProps {
  /** Direct diff content to display */
  diffContent?: string;
  /** Candidate ID to fetch diff from /ea/status */
  candidateId?: string;
  /** Run ID required if candidateId is provided */
  runId?: string;
  /** Custom className */
  className?: string;
}
```

### Features

1. ✅ **Lightweight** - No heavy dependencies (just React hooks)
2. ✅ **Read-Only** - Displays diff content only (no apply functionality)
3. ✅ **Flexible** - Can accept diff content directly or fetch from EA status
4. ✅ **Monospaced Display** - Uses `<pre>` with `font-mono` for proper formatting
5. ✅ **Loading/Error States** - Handles async fetching gracefully
6. ✅ **Reusable** - Can be used anywhere (EAPanel, modal, etc.)

### Usage Examples

#### Example 1: Direct Diff Content

```typescript
import { DiffViewer } from '../components/DiffViewer';

<DiffViewer 
  diffContent="--- a/file.py\n+++ b/file.py\n@@ -1,3 +1,3 @@\n print('hello')\n-print('old')\n+print('new')\n"
  className="h-96"
/>
```

#### Example 2: Fetch from EA Status (by Candidate ID)

```typescript
import { DiffViewer } from '../components/DiffViewer';

<DiffViewer 
  candidateId="candidate-123"
  runId="run-456"
  className="h-96"
/>
```

#### Example 3: Use in EAPanel

```typescript
// In EAPanel.tsx
import { DiffViewer } from '../components/DiffViewer';

// When viewing a candidate:
<Dialog open={showDiffDialog}>
  <DialogContent className="max-w-4xl h-[80vh]">
    <DialogHeader>
      <DialogTitle>Diff for Candidate {selectedCandidate?.id}</DialogTitle>
    </DialogHeader>
    <DiffViewer 
      candidateId={selectedCandidate?.id}
      runId={runId}
    />
  </DialogContent>
</Dialog>
```

### Implementation Details

#### Fetching Logic

1. **Direct Content**: If `diffContent` prop provided, use it directly
2. **EA Status Fetch**: If `candidateId` + `runId` provided:
   - Fetch `/ea/status?run_id={runId}`
   - Find candidate by ID
   - Extract `artifacts.diff_path`
   - Fetch diff content from backend

#### Backend Endpoint Required

The component attempts to fetch diff content from:
- `/api/artifacts/{artifactId}` - If diff path looks like a UUID
- `/api/diffs/file?path={diffPath}` - Otherwise (may need to be created)

**Note**: If these endpoints don't exist, you may need to:
1. Add a backend endpoint to serve diff files by path
2. Or modify the component to use a different approach

### Component Structure

```typescript
export function DiffViewer({ diffContent, candidateId, runId, className }) {
  // State: content, loading, error
  // useEffect: Fetch logic
  // Render: Loading / Error / Empty / Content states
}
```

### Rendering

- **Loading**: Shows spinner with "Loading diff..." message
- **Error**: Shows alert icon with error message
- **Empty**: Shows file icon with "No diff available" message
- **Content**: Renders diff in `<pre>` with monospaced font, proper whitespace handling

### Styling

- Uses Tailwind CSS classes
- `font-mono` for monospaced text
- `whitespace-pre-wrap` for preserving formatting
- Scrollable container for long diffs
- Border and rounded corners for visual clarity

---

## 4. Backend Integration

### Required Endpoint

To fully support fetching diff files by path, a backend endpoint is recommended:

```python
@router.get("/diffs/file")
async def get_diff_file(path: str = Query(...)):
    """Get diff file content by path."""
    try:
        diff_path = Path(path)
        if not diff_path.exists():
            return JSONResponse(
                status_code=404,
                content={"error": "Diff file not found"}
            )
        content = diff_path.read_text()
        return Response(content=content, media_type="text/plain")
    except Exception as e:
        return JSONResponse(
            status_code=500,
            content={"error": str(e)}
        )
```

### Alternative: Use Existing Artifacts Endpoint

If diff paths are stored as artifact IDs, the existing `/api/artifacts/{artifact_id}` endpoint can be used.

---

## 5. Summary

### Existing Component

- ✅ **DiffsPanel** exists - Full-featured diff panel using Monaco Editor
- ❌ **Not reusable** - Tightly coupled to store and workflow
- ⚠️ **Heavy** - Monaco Editor dependency

### New Component

- ✅ **DiffViewer** created - Minimal, read-only diff previewer
- ✅ **Reusable** - Can be used in any context (EAPanel, modals, etc.)
- ✅ **Lightweight** - No heavy dependencies
- ✅ **Fetches from EA Status** - Automatically retrieves diff path from `/ea/status`
- ⚠️ **Backend Endpoint** - May need to add endpoint to serve diff files by path

### Recommendations

1. ✅ **Component Created** - `DiffViewer.tsx` ready to use
2. 📋 **Add Backend Endpoint** - Consider adding `/api/diffs/file?path=...` endpoint
3. 📋 **Integrate in EAPanel** - Add diff viewer to candidate details view
4. 📋 **Enhance Later** - Optional: Add syntax highlighting or unified diff parsing

---

**Report Generated**: 2024-12-27
**Status**: ✅ **DiffViewer Component Created**
**Location**: `frontend-react/src/components/DiffViewer.tsx`
