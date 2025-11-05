# Analysis: What Happened and What's Missing

## What Happened

### The Bug
- **Location**: `backend/services/code_reviewer.py` line 239
- **Issue**: `from backend.services.code_graph import get_code_graph` 
- **Problem**: `get_code_graph` doesn't exist, should be `get_code_graph_builder`
- **Usage**: Line 241 uses `graph = get_code_graph(project_root=project_root)` which also needs updating

### The LLM's Attempted Fix
**What it got right:**
1. ✅ Identified the correct replacement function (`get_code_graph_builder`)
2. ✅ Understood the builder pattern is needed
3. ✅ Attempted to fix both import (line 239) and usage (line 241)
4. ✅ Generated unified diff format structure

**What went wrong:**
1. ❌ Used literal placeholder text `"context line before"` and `"context line after"` from the example
2. ❌ Didn't extract actual file content from the provided context
3. ❌ Generated placeholder code like `get_code_graph(...)` instead of actual code
4. ❌ Diff won't match the actual file, so it can't be applied

### The Generated Diff
```diff
@@ -238,3 +238,3 @@
 context line before                    ← PLACEHOLDER (should be real line 237)
-from backend.services.code_graph import get_code_graph
+from backend.services.code_graph import get_code_graph_builder
 context line after                     ← PLACEHOLDER (should be real line 240)

@@ -238,3 +238,3 @@
 context line before                    ← PLACEHOLDER  
-get_code_graph(...)                    ← PLACEHOLDER (should be real line 241)
+builder = get_code_graph_builder()
+graph = builder.build_graph(...)
```

### Actual File Content (lines 236-242)
```python
236|            if not findings and settings.feature_graph:
237|                # Use code graph for static analysis
238|                try:
239|                    from backend.services.code_graph import get_code_graph
240|                    
241|                    graph = get_code_graph(project_root=project_root)
242|                    if graph:
```

## Root Cause Analysis

### What I Provide to LLM:
1. ✅ Full file context with **actual line numbers** and **real code**:
   ```python
   236|            if not findings and settings.feature_graph:
   237|                # Use code graph for static analysis
   238|                try:
   239| >>> ERROR LINE <<< from backend.services.code_graph import get_code_graph
   240|                    
   241|                    graph = get_code_graph(project_root=project_root)
   242|                    if graph:
   ```

2. ✅ Example format showing **placeholder text**:
   ```
   context line before
   -from {module_path} import {failing_function}
   +from {module_path} import get_code_graph_builder
   context line after
   ```

### The Problem:
**The LLM doesn't understand the connection:**
- It sees the example with placeholder text
- It sees the actual code in the context section
- **But it copies the placeholders literally** instead of extracting real lines from context

### What I Would Do (and the system should too):
1. **Read the actual file** ✓ (System does this)
2. **Show context with line numbers** ✓ (System does this)
3. **Extract actual lines** for the diff:
   - Look at line 237: `# Use code graph for static analysis`
   - Look at line 239: `from backend.services.code_graph import get_code_graph`
   - Look at line 240: `                    ` (blank line)
   - Use THESE actual lines in the diff
4. **Generate diff with real content**:
   ```diff
   @@ -237,4 +237,4 @@
       # Use code graph for static analysis
       try:
   -    from backend.services.code_graph import get_code_graph
   +    from backend.services.code_graph import get_code_graph_builder
       
   @@ -240,2 +240,3 @@
       
   -    graph = get_code_graph(project_root=project_root)
   +    builder = get_code_graph_builder()
   +    graph = builder.build_graph(project_root=project_root)
   ```

## What's Missing

### 1. **Explicit Connection Instruction**
The prompt doesn't explicitly tell the LLM:
- "Use the ACTUAL lines from the context code above"
- "Replace 'context line before/after' with real code from lines shown"
- "Extract lines from the numbered context section"

### 2. **Better Example Format**
The example should show:
- Real code snippets (not placeholders)
- How to extract from the context
- Clear connection between context and diff

### 3. **Context Extraction Helper**
The system should:
- **Pre-extract the actual context lines** around each error/usage
- **Provide them explicitly** in the prompt as "Use these lines:"
- Make it impossible for LLM to use placeholders

### 4. **Diff Validation Against Actual File**
Before accepting a patch, validate:
- Does the diff match actual file content?
- Are context lines real (not placeholders)?
- Can the patch actually be applied?

### 5. **Template Variables in Example**
Instead of:
```
context line before
-from {module_path} import {failing_function}
+from {module_path} import get_code_graph_builder
context line after
```

Should be:
```
# Actual lines from context (line 237-240):
            # Use code graph for static analysis
            try:
-            from backend.services.code_graph import get_code_graph
+            from backend.services.code_graph import get_code_graph_builder
            
```

## The Fix Needed

The system needs to **pre-extract and explicitly provide** the actual context lines that should appear in the diff, rather than relying on the LLM to figure it out from a template example.

This is what I do: I don't show a template - I show the actual code and say "generate a diff that changes these specific lines".

