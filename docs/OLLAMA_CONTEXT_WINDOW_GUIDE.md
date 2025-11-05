# How to Increase Ollama Context Window Size

**Date**: 2025-11-03  
**Guide**: Configure larger context windows for Ollama models (like Claude 3.5 Sonnet 1M)

---

## 🎯 Overview

Ollama models have a default context window (usually 4k-32k tokens), but you can **increase it** if your hardware supports it. This allows you to use larger contexts similar to premium cloud models.

---

## ⚙️ Configuration

### Option 1: Environment Variable (Recommended)

Add to your `.env` file:

```env
# Increase context window for Ollama models
OLLAMA_CONTEXT_WINDOW=65536

# Common values:
# 16384  - 16k tokens (moderate VRAM)
# 32768  - 32k tokens (good balance)
# 65536  - 64k tokens (requires more VRAM)
# 131072 - 128k tokens (requires significant VRAM)
# 262144 - 256k tokens (requires high-end GPU)
```

### Option 2: Model-Specific Settings

The system automatically uses model defaults, but you can override per model:

```env
MODEL_ID=deepseek-coder-v2:32b
OLLAMA_CONTEXT_WINDOW=65536  # Override to 64k
```

---

## 📊 VRAM Requirements

**Context window size affects VRAM usage:**

| Context Window | Approximate VRAM (16B model) | Approximate VRAM (32B model) |
|----------------|------------------------------|------------------------------|
| 4k tokens      | ~8 GB                        | ~16 GB                       |
| 16k tokens     | ~12 GB                       | ~24 GB                       |
| 32k tokens     | ~16 GB                       | ~32 GB                       |
| 64k tokens     | ~24 GB                       | ~48 GB                       |
| 128k tokens    | ~40 GB                       | ~80 GB                       |
| 256k tokens    | ~72 GB                       | ~144 GB                      |

**Note**: These are rough estimates. Actual VRAM usage depends on:
- Model size (16B vs 32B)
- Quantization (Q4, Q5, Q8)
- KV cache settings
- Batch size

---

## 🚀 How It Works

### Current Implementation

1. **System checks `OLLAMA_CONTEXT_WINDOW`** first
2. **If set (> 0)**: Uses your custom value
3. **If not set**: Uses model-specific default
4. **Sets `num_ctx`** in Ollama API options

### Example

**Before** (using default):
```python
# deepseek-coder-v2:16b uses 16k default
num_ctx = 16384
```

**After** (with override):
```env
OLLAMA_CONTEXT_WINDOW=65536
```

```python
# Now uses 64k context window
num_ctx = 65536
```

---

## 🎯 Step-by-Step Guide

### 1. Check Your GPU VRAM

```bash
# Windows (PowerShell)
nvidia-smi

# Linux
nvidia-smi
```

### 2. Choose a Context Window Size

Based on your VRAM:
- **8GB VRAM**: 16k tokens max
- **16GB VRAM**: 32k tokens max
- **24GB VRAM**: 64k tokens max
- **32GB+ VRAM**: 128k+ tokens possible

### 3. Update `.env`

```env
# Example: Increase to 64k tokens
OLLAMA_CONTEXT_WINDOW=65536

# Or use a model with larger default context
MODEL_ID=llama3.2:3b  # Default 128k context
```

### 4. Restart Backend

```bash
# Restart the backend to apply changes
python startback.py
```

### 5. Verify

The system will log:
```
Using OLLAMA_CONTEXT_WINDOW override: 65536 tokens
```

---

## 📝 Model-Specific Recommendations

### DeepSeek Coder v2 16B

**Default**: 16k tokens  
**Recommended Override**:
- 8GB VRAM: `OLLAMA_CONTEXT_WINDOW=16384` (16k)
- 16GB VRAM: `OLLAMA_CONTEXT_WINDOW=32768` (32k)
- 24GB VRAM: `OLLAMA_CONTEXT_WINDOW=65536` (64k)

### DeepSeek Coder v2 32B

**Default**: 32k tokens  
**Recommended Override**:
- 16GB VRAM: `OLLAMA_CONTEXT_WINDOW=32768` (32k)
- 24GB VRAM: `OLLAMA_CONTEXT_WINDOW=65536` (64k)
- 32GB+ VRAM: `OLLAMA_CONTEXT_WINDOW=131072` (128k)

### Llama 3.2 3B

**Default**: 128k tokens (already large!)  
**Override**: Usually not needed, but can increase:
- `OLLAMA_CONTEXT_WINDOW=262144` (256k) if you have enough VRAM

---

## ⚠️ Important Notes

### 1. **VRAM Limits**

Increasing context window **exponentially increases VRAM usage**. If you exceed your GPU's VRAM:
- Ollama will fail to load the model
- You'll see "out of memory" errors
- Reduce `OLLAMA_CONTEXT_WINDOW` or use a smaller model

### 2. **Performance Impact**

Larger context windows:
- ✅ **Better**: More context for complex tasks
- ❌ **Slower**: More tokens to process
- ❌ **More VRAM**: Higher memory usage

### 3. **Model Limitations**

Some models have **hard limits** on context window size. If you set `OLLAMA_CONTEXT_WINDOW` too high:
- Ollama may ignore it
- Model may not work correctly
- Check model documentation for max context

---

## 🔍 Testing

### Test Context Window

1. **Set a higher value**:
   ```env
   OLLAMA_CONTEXT_WINDOW=65536
   ```

2. **Restart backend**

3. **Check logs**:
   ```
   Using OLLAMA_CONTEXT_WINDOW override: 65536 tokens
   ```

4. **Test with large prompt**:
   - Send a prompt > 32k tokens
   - Should not truncate if context window is 64k+
   - Check logs for truncation warnings

---

## 💡 Pro Tips

### 1. **Start Small, Increase Gradually**

Don't jump to 256k immediately:
1. Start with 32k (`OLLAMA_CONTEXT_WINDOW=32768`)
2. Test if it works
3. Increase to 64k if stable
4. Continue until you hit VRAM limits

### 2. **Use Quantized Models**

Quantized models use less VRAM:
- `deepseek-coder-v2:16b-q4` vs `deepseek-coder-v2:16b`
- Q4 quantization allows ~2x larger context windows

### 3. **Monitor VRAM Usage**

```bash
# Watch VRAM while testing
watch -n 1 nvidia-smi
```

### 4. **Balance Context vs Performance**

- **Small context (16k)**: Fast, good for most tasks
- **Medium context (64k)**: Balanced, handles complex codebases
- **Large context (128k+)**: Slower, but can handle entire projects

---

## 📋 Quick Reference

### Common Context Window Sizes

```env
# Small (fits 8GB VRAM)
OLLAMA_CONTEXT_WINDOW=16384   # 16k tokens

# Medium (fits 16GB VRAM)
OLLAMA_CONTEXT_WINDOW=32768   # 32k tokens

# Large (fits 24GB VRAM)
OLLAMA_CONTEXT_WINDOW=65536   # 64k tokens

# Very Large (fits 32GB+ VRAM)
OLLAMA_CONTEXT_WINDOW=131072  # 128k tokens
OLLAMA_CONTEXT_WINDOW=262144  # 256k tokens
```

### Disable Override

```env
# Use model default instead of override
OLLAMA_CONTEXT_WINDOW=-1
```

---

## 🎬 Example Configuration

### For DeepSeek Coder v2 32B with 64k Context

```env
MODEL_PROVIDER=local
MODEL_ID=deepseek-coder-v2:32b
OLLAMA_CONTEXT_WINDOW=65536
```

This gives you:
- ✅ **64k token context window** (vs default 32k)
- ✅ **2x more context** for complex tasks
- ✅ **Similar to Claude 3.5 Sonnet** (200k is cloud-only)

---

## ✅ Summary

**To increase context window**:
1. Set `OLLAMA_CONTEXT_WINDOW` in `.env`
2. Choose value based on your VRAM
3. Restart backend
4. Test with large prompts

**The system automatically**:
- Uses your override if set
- Falls back to model default if not
- Adjusts prompt truncation accordingly
- Logs the context window being used

**Result**: You can now use **64k, 128k, or even 256k token contexts** with Ollama models, similar to premium cloud models! 🚀





