# Tool Calling Fix ✅

## Issue
The LLM assistant responds with text explaining what it "could" do instead of actually calling tools to see the directory.

## Root Cause
1. **LLM not following tool call instructions** - The model is returning text instead of JSON tool calls
2. **Prompt not forceful enough** - Instructions were too passive ("you can use tools")
3. **No JSON mode enforcement** - Ollama models need stronger prompting for JSON output

## Fixes Applied

### 1. ✅ Enhanced Tool Call Instructions
- Made instructions more direct: "YOU MUST USE TOOLS TO ANSWER USER QUESTIONS"
- Added specific examples for directory listing
- Emphasized "ALWAYS use tools first" for codebase questions

### 2. ✅ Enhanced System Prompt
- Changed from "You can use tools" to "ALWAYS USE TOOLS FIRST"
- Made it clear that tools should be called BEFORE answering

### 3. ✅ Added JSON Format Parameter
- Attempting to use `format: "json"` parameter (if Ollama model supports it)
- This helps enforce JSON output for better tool call parsing

### 4. ✅ Added Better Logging
- Logging LLM output buffer for debugging
- Warning when LLM returns text instead of JSON
- Better visibility into tool call extraction

## Expected Behavior Now

When user asks "can you see my directory?":
1. ✅ LLM should call `list_directory` tool with `{"dir_path": "."}`
2. ✅ Tool executes and returns directory listing
3. ✅ LLM then responds with actual directory contents

## If Still Not Working

If the LLM still doesn't call tools:
1. Check backend logs for "No tool calls extracted" warnings
2. Check what the LLM is actually returning (logged in buffer)
3. May need to use a different model or adjust prompting further

---

**Try asking "can you see my directory?" again - it should now actually call the tool!** 🚀

