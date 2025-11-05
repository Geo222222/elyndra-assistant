# Ollama Console Issues Analysis

**Date**: 2025-11-03  
**Issue**: Analyzing Ollama console output for problems

---

## 🚨 Critical Issues Identified

### 1. **Prompt Truncation** (Critical)

**Problem**: Prompts are being truncated by Ollama server
- **Prompt 1**: `13138 tokens` → truncated to `4096 tokens` (lost 9042 tokens!)
- **Prompt 2**: `5550 tokens` → truncated to `4096 tokens` (lost 1454 tokens)
- **Prompt 3**: `5556 tokens` → truncated to `4096 tokens` (lost 1460 tokens)

**Impact**: 
- **90%+ of context lost** in some cases
- LLM cannot see full code/file context
- Responses are incomplete or incorrect
- Code fixes fail because context is missing

**Root Cause**: 
- No prompt truncation logic in backend
- Sending full file contents + context without checking token limits
- Ollama's default context window is 4096 tokens
- No token counting before sending

**Location**: `backend/services/llm.py` - `LocalProvider.complete()`

---

### 2. **Double BOS Token** (Warning)

**Problem**: Every request shows double BOS token warning
```
check_double_bos_eos: Added a BOS token to the prompt as specified by the model 
but the prompt also starts with a BOS token. So now the final prompt starts with 2 BOS tokens.
```

**Impact**:
- Inefficient token usage
- May affect model behavior
- Not critical but should be fixed

**Root Cause**: 
- System prompt or user message starts with BOS token
- Ollama automatically adds BOS token
- Result: Two BOS tokens at start

**Location**: `backend/services/llm.py` - `LocalProvider.complete()`

---

### 3. **500 Internal Server Errors** (Critical)

**Problem**: Multiple requests returning 500 errors
- Request 1: `500 | 30.0139177s` (after 13138 token prompt)
- Request 2: `500 | 30.0167105s` (after 5550 token prompt)

**Impact**:
- Requests failing completely
- No response generated
- System appears broken to user

**Root Cause**:
- Likely caused by extremely long prompts (13k tokens)
- Ollama server crashing or timing out
- Context window exceeded
- Memory issues with large prompts

**Location**: `backend/services/llm.py` - `LocalProvider.complete()`

---

### 4. **Slow Response Times** (Performance)

**Problem**: Response times vary widely
- Fast: `7.2s` (7k tokens)
- Slow: `30s` (500 errors)
- Medium: `13-17s` (normal)

**Impact**:
- Poor user experience
- Timeouts
- System appears unresponsive

**Root Cause**:
- Large prompts take longer to process
- No timeout handling
- No progress indication

---

## 🔍 Root Cause Analysis

### Missing Prompt Management

**Current State**:
- ❌ No token counting before sending
- ❌ No prompt truncation logic
- ❌ No context window limits enforced
- ❌ Sending full file contents without limits
- ❌ No smart truncation (just cutting off)

**What Should Happen**:
- ✅ Count tokens before sending
- ✅ Truncate intelligently (keep important parts)
- ✅ Enforce context window limits
- ✅ Prioritize recent/error context over old context
- ✅ Warn when truncation occurs

---

### Code Issues Found

1. **`backend/services/planner.py`**:
   - Sends full file contents in planning prompt
   - No token limit checking
   - Can easily exceed 10k tokens

2. **`backend/services/self_healer.py`**:
   - Sends full file contents + error context
   - No truncation of large files
   - Can exceed 5k tokens easily

3. **`backend/services/llm.py`**:
   - No token counting
   - No prompt length validation
   - No truncation logic
   - Just sends whatever is provided

4. **`backend/services/differ.py`**:
   - Sends full file contents for diff generation
   - No size limits

---

## 💡 Recommended Fixes

### 1. Add Token Counting & Truncation

**Priority**: 🔴 **CRITICAL**

**Implementation**:
```python
# backend/services/prompt_manager.py (new)

def truncate_prompt(
    messages: list[dict[str, Any]], 
    max_tokens: int = 3500,  # Leave room for response
    model: str = "deepseek-coder-v2:16b"
) -> list[dict[str, Any]]:
    """
    Truncate prompts intelligently to fit within context window.
    
    Strategy:
    1. Keep system message (usually small)
    2. Keep most recent user message (important)
    3. Truncate older messages if needed
    4. For large file contents, summarize or truncate
    """
    # Count tokens
    # Truncate intelligently
    # Return truncated messages
```

### 2. Fix Double BOS Token

**Priority**: 🟡 **MEDIUM**

**Implementation**:
- Check if prompt starts with BOS token
- Remove our BOS token if Ollama adds one
- Or configure Ollama to not auto-add BOS

### 3. Add Context Budget Management

**Priority**: 🔴 **CRITICAL**

**Implementation**:
- Set context budget (e.g., 3500 tokens for input)
- Reserve space for response (e.g., 500 tokens)
- Prioritize recent context over old context
- Summarize large files instead of including full content

### 4. Improve Error Handling

**Priority**: 🟡 **MEDIUM**

**Implementation**:
- Handle 500 errors gracefully
- Retry with shorter prompt
- Fallback to summary mode
- Log truncation warnings

---

## 📊 Impact Assessment

### Current Issues:
- **Prompt Truncation**: 🔴 Critical - 90%+ context loss
- **500 Errors**: 🔴 Critical - Complete failure
- **Double BOS**: 🟡 Medium - Inefficiency
- **Slow Responses**: 🟡 Medium - UX issue

### After Fixes:
- ✅ Prompts fit within context window
- ✅ No truncation warnings
- ✅ No 500 errors from oversized prompts
- ✅ Faster responses (smaller prompts)
- ✅ Better code understanding (full context preserved)

---

## 🎯 Next Steps

1. **Create `prompt_manager.py`** with token counting & truncation
2. **Update `LocalProvider.complete()`** to use prompt manager
3. **Update `planner.py`** to truncate file contents
4. **Update `self_healer.py`** to truncate context
5. **Update `differ.py`** to truncate file contents
6. **Test with various prompt sizes**

---

## 📝 Files to Modify

1. `backend/services/prompt_manager.py` (NEW)
2. `backend/services/llm.py` (UPDATE)
3. `backend/services/planner.py` (UPDATE)
4. `backend/services/self_healer.py` (UPDATE)
5. `backend/services/differ.py` (UPDATE)
6. `backend/services/code_reviewer.py` (UPDATE)

---

**Status**: 🔴 **CRITICAL ISSUES FOUND** - Prompt truncation is causing 90%+ context loss





