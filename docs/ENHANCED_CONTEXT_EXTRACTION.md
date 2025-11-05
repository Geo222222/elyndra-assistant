# Enhanced Context Extraction - LLM Self-Healing Upgrade

## Summary

The self-healing service has been upgraded with **comprehensive context extraction capabilities** similar to how I work. The LLM now receives much richer context to generate better fixes.

## What Was Enhanced

### 1. **Full Function/Class Context Extraction** ✅
- **Before**: Only 5 lines around the error
- **After**: Extracts entire function/class containing the error
- **Method**: 
  - Searches backwards for function/class definition
  - Detects indentation boundaries
  - Extracts complete function scope (min 20 lines, max 100 lines)

### 2. **Import Analysis** ✅
- **Before**: Basic import list
- **After**: 
  - Extracts all imports from the file (first 20)
  - Identifies the failing import specifically
  - Extracts module path and function name from error message

### 3. **Imported File Analysis** ✅
- **Before**: No analysis of imported file
- **After**:
  - Reads the imported file (e.g., `backend/services/code_graph.py`)
  - Extracts **all available function definitions** from that file
  - Lists them with line numbers and signatures
  - Shows what functions are actually available (not just what failed)

### 4. **Codebase Search** ✅
- **Before**: No search
- **After**:
  - Searches codebase for similar import patterns
  - Searches for correct function name variations (e.g., `get_code_graph_builder` instead of `get_code_graph`)
  - Finds usage examples from other files
  - Shows how similar imports are used elsewhere

### 5. **Code Graph Integration** ✅
- **Before**: No code graph usage
- **After**:
  - Queries code graph for correct function name
  - Finds function definitions with signatures
  - Shows usage examples from code graph
  - Tries common name variations (e.g., `_builder`, `_manager`)

## Enhanced Prompt Structure

The LLM now receives:

```
ERROR: [error message]
FILE: [file path]
ERROR LINE: [line number] (in function/class at lines X to Y)

Failing import: [function] from [module]

Current file imports:
```python
[all imports]
```

Full function/class context where error occurs:
```python
[complete function/class code]
```

Imported module ([file]) - available functions:
  - function1 (line X): signature
  - function2 (line Y): signature
  ...

Imported file contents (first 3000 chars):
```python
[imported file content]
```

Code graph found correct function 'X':
  File: path:line
  Kind: function
  Signature: ...
  Usage examples:
    file1:line1
    file2:line2

Found N usages of 'module':
  [usage examples with context]

Found correct function 'X' usage:
  file1:line1 - code
  file2:line2 - code
```

## Key Improvements

### Context Extraction
- ✅ Full function/class scope (not just 5 lines)
- ✅ Detects function boundaries intelligently
- ✅ Includes all relevant context within the function

### Import Analysis
- ✅ Extracts failing function name: `get_code_graph`
- ✅ Extracts module path: `backend.services.code_graph`
- ✅ Reads the imported file to see what's actually available

### Available Functions Discovery
- ✅ Scans imported file for all function definitions
- ✅ Lists them with line numbers and signatures
- ✅ Helps LLM find the correct replacement function

### Codebase Search
- ✅ Searches for similar import patterns
- ✅ Searches for correct function name (e.g., `get_code_graph_builder`)
- ✅ Finds real usage examples from other files
- ✅ Shows how it's used elsewhere in the codebase

### Code Graph Integration
- ✅ Queries code graph for function definitions
- ✅ Finds signatures and usage examples
- ✅ Tries name variations automatically

## Example Flow

1. **Error Detected**: `ImportError: cannot import name 'get_code_graph' from 'backend.services.code_graph'`

2. **Context Extraction**:
   - Function context: Lines 236-250 (full function scope)
   - Imports: All imports from the file
   - Imported file: `backend/services/code_graph.py`

3. **Available Functions Found**:
   - `get_code_graph_builder` (line 555)
   - `CodeGraphBuilder` (line 63)
   - Other functions...

4. **Codebase Search**:
   - Found usages of `get_code_graph_builder` in other files
   - Shows how it's used: `builder = get_code_graph_builder()`

5. **Code Graph Query**:
   - Found `get_code_graph_builder` definition
   - Shows signature and usage examples

6. **LLM Prompt**:
   - All context above provided to LLM
   - LLM sees what functions are available
   - LLM sees correct usage patterns
   - LLM generates correct fix

## Results

✅ **LLM can now**:
- See the complete function context
- See what functions are actually available in the imported file
- See how similar imports are used elsewhere
- Generate fixes that match existing code patterns

✅ **Better Fixes**:
- More accurate function name replacement
- Matches existing usage patterns
- Understands the full context of the error
- Follows codebase conventions

## Status

✅ **Enhanced context extraction**: COMPLETE
✅ **Import analysis**: COMPLETE
✅ **Imported file analysis**: COMPLETE
✅ **Codebase search**: COMPLETE
✅ **Code graph integration**: COMPLETE

The system now provides LLM with context similar to what I have access to, enabling much better fix generation!

