# Tool Evolution Tiering System

## Summary
Implemented tiered evolution system where tools are classified by impact level, each with different evolution modes and generation limits. High-impact tools get full lineage evolution (12 generations), mid-impact tools get moderate evolution (5 generations), and low-impact tools only get simple fixes when error spikes occur.

---

## ✅ Changes Made

### 1. Tool Classifier (`backend/services/tool_classifier.py`)
**New Service**: Classifies tools by impact and sets evolution configuration

**Tool Tiers**:

#### **HIGH IMPACT** (evolution_mode=True, max_generations=12)
- **Criteria**: High usage, versionable logic, measurable metrics, critical
- **Tools**:
  - `read_file` - Core file operations, constantly used
  - `code_search` - Complex search logic, can be optimized
  - `vector_index` - Indexing performance critical
  - `vector_search` - Search quality can improve
  - `list_directory` - Frequently used, can optimize

#### **MID IMPACT** (evolution_mode=True, max_generations=5)
- **Criteria**: Medium usage, some versionable logic, measurable
- **Tools**:
  - `search_code` - Used frequently but simpler logic
  - `find_todos` - Niche use, but can be improved
  - `retrieve_memory` - Memory operations, can optimize
  - `store_memory` - Memory operations, can optimize
  - `search_memory` - Memory search, can improve
  - `test_frontend` - Testing tool, can be enhanced
  - `get_page_snapshot` - Testing tool, can be enhanced

#### **LOW IMPACT** (evolution_mode=False, max_generations=2)
- **Criteria**: Low usage OR very stable OR simple/rarely changed
- **Tools**:
  - `system_info` - Simple diagnostic, stable
  - `get_performance_metrics` - Diagnostic, stable
  - `check_project_health` - Diagnostic, stable
  - `diagnostics` - Diagnostic tools, rarely need changes
  - `browser_test` - Testing tool, stable API
  - `zip_ingest` - Utility, rarely used

### 2. Evolution Mode Flag
**ToolEvolutionConfig** includes:
- `evolution_mode: bool` - Whether tool gets full lineage evolution
- `max_generations: int` - Maximum generation depth (1-12)
- `tier: str` - "high", "mid", or "low"

### 3. Generation Limits
- **High Impact**: 12 generations (full evolution)
- **Mid Impact**: 5 generations (moderate evolution)
- **Low Impact**: 2 generations (simple fixes only)
- **Absolute Max**: 12 (cap for all tools)

### 4. Improved Selection Logic
**File**: `backend/services/improvement_orchestrator.py`

**Changes**:
- Checks `evolution_mode` before running full evolution
- Low-impact tools: Only generate challengers if error spike (failure_rate >= 30%)
- High-impact tools: Always generate challengers with full lineage tracking
- Mid-impact tools: Generate challengers occasionally with moderate lineage tracking

**Selection Strategy**:
- **Evolution Mode ON**: Uses combined CMPP + fitness (70% CMPP, 30% fitness)
- **Evolution Mode OFF**: Uses immediate fitness only (no lineage tracking)

---

## 📊 Tool Classification Criteria

### High Impact (Full Evolution):
- ✅ High usage frequency
- ✅ Versionable logic (can mutate, prompt-tweak, refactor)
- ✅ Measurable performance metrics
- ✅ Critical to system operation

### Mid Impact (Moderate Evolution):
- ✅ Medium usage frequency
- ✅ Some versionable logic
- ✅ Measurable but less critical
- ✅ Can benefit from occasional improvements

### Low Impact (Simple Fixes):
- ✅ Low usage frequency **OR**
- ✅ Very stable with low failure rate **OR**
- ✅ Simple/rarely changed **OR**
- ✅ Limited versionable logic

---

## 🔄 Evolution Workflow

### High Impact Tool Flow:
1. **Always** generate challengers
2. Create variants in lineage tracker
3. Calculate CMPP scores
4. Select best using combined score (70% CMPP, 30% fitness)
5. Can evolve up to 12 generations

### Mid Impact Tool Flow:
1. **Occasionally** generate challengers
2. Create variants in lineage tracker
3. Calculate CMPP scores
4. Select best using combined score (70% CMPP, 30% fitness)
5. Can evolve up to 5 generations

### Low Impact Tool Flow:
1. **Only** generate challengers if error spike (failure_rate >= 30%)
2. **No** lineage tracking (evolution_mode=False)
3. Select best using immediate fitness only
4. Limited to 2 generations (simple fixes)

---

## 🎯 Benefits

1. **Resource Efficiency**: Don't waste cycles on low-impact tools
2. **Targeted Evolution**: Focus on tools that benefit most
3. **Flexible Configuration**: Per-tool generation limits
4. **Error Spike Handling**: Low-impact tools still get fixed when needed
5. **Scalability**: High-impact tools get full treatment, others get simpler approach

---

## 📝 Example Scenarios

### Scenario 1: High-Impact Tool (read_file)
- `evolution_mode = True`
- `max_generations = 12`
- Always generates challengers
- Full CMPP lineage tracking
- Can evolve deeply (12 generations)

### Scenario 2: Mid-Impact Tool (search_code)
- `evolution_mode = True`
- `max_generations = 5`
- Generates challengers occasionally
- Moderate CMPP lineage tracking
- Can evolve moderately (5 generations)

### Scenario 3: Low-Impact Tool (system_info)
- `evolution_mode = False`
- `max_generations = 2`
- Only generates challengers if error spike
- No lineage tracking
- Simple fixes only (2 generations max)

---

## 🔧 Configuration

### Default Classifications:
- **High Impact**: `read_file`, `code_search`, `vector_index`, `vector_search`, `list_directory`
- **Mid Impact**: `search_code`, `find_todos`, `retrieve_memory`, `store_memory`, `search_memory`, `test_frontend`, `get_page_snapshot`
- **Low Impact**: `system_info`, `get_performance_metrics`, `check_project_health`, `diagnostics`, `browser_test`, `zip_ingest`

### Manual Override:
```python
tool_classifier.update_config(
    tool_name="my_tool",
    evolution_mode=True,
    max_generations=8,
)
```

### Dynamic Classification:
Tool classifier can adjust based on usage statistics:
- High usage + high failure → Promote to more generations
- Low usage + low failure → Demote to fewer generations

---

**Status**: ✅ Tiered evolution system implemented with per-tool generation limits and evolution mode flags!

