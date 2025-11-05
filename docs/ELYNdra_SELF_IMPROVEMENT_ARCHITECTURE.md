# Elyndra Self-Improvement Architecture

## Core Philosophy

**Elyndra is not a one-off automation system, but a recursive intelligence layer** — an AI software engineer that builds, extends, and repairs software, including itself.

### The Autonomy Chain

Elyndra mirrors the human programmer lifecycle:

```
User Intent → Plan → Diff → Apply → Test → Review → Commit → Improve
                 ↓                                    ↑
                 └─────────── Self-Improvement ───────┘
```

### Self-Improvement Scope

Elyndra improves **its own components**:
- ✅ **Planner** (generates change plans)
- ✅ **Differ** (generates unified diffs)
- ✅ **Tester** (runs tests in isolated worktrees)
- ✅ **Reviewer** (reviews code changes)
- ✅ **Healer** (fixes code errors)
- ✅ **Patcher** (applies changes safely)
- ✅ **Orchestrator** (coordinates improvement cycles)
- ✅ **Tool Generator** (creates new tools dynamically)

All services are **evolvable components**, not static infrastructure.

---

## Current Architecture Assessment

### ✅ What's Working

1. **Core Improvement Loop**
   - Improvement Orchestrator manages Champion-Challenger cycles
   - Lineage tracking with CMPP (Clade-Metaproductivity)
   - Tool evolution with tiered generation limits (12/5/2)

2. **Self-Healing**
   - `self_healer` uses LLM + evolutionary algorithms to fix errors
   - Can improve itself (recursive)

3. **Tool Generation**
   - `tool_generator` creates new tools dynamically
   - Tools can be evolved by Improvement Orchestrator

### ⚠️ What Needs Enhancement

1. **Service Evolution Configuration**
   - Services (planner, differ, code_reviewer, test_runner) are NOT in tool_classifier
   - They should have evolution_mode and max_generations like tools
   - Currently marked as "not integrated with orchestrator" but they SHOULD be

2. **Orchestrator Self-Improvement**
   - Orchestrator marked as "not evolution_ready" but it should be
   - Should be able to improve itself (meta-recursion)
   - Currently in CRITICAL_TOOLS requiring approval (good safety)

3. **Service-to-Tool Bridge**
   - Services need to be treated as evolvable tools
   - Should register services in tool_classifier
   - Should allow Improvement Orchestrator to evolve services

---

## Recommended Enhancements

### 1. Register Services as Evolvable Tools

**File**: `backend/services/tool_classifier.py`

Add service configurations:

```python
# SERVICE TOOLS: Core pipeline components (should evolve deeply)
service_tools = [
    "planner",           # High impact: Core planning logic
    "differ",            # High impact: Diff generation quality
    "code_reviewer",     # High impact: Review quality
    "test_runner",       # High impact: Test reliability
    "patcher",           # High impact: Patch application safety
    "self_healer",       # High impact: Self-healing effectiveness
    "tool_generator",    # High impact: Tool generation quality
]

for tool_name in service_tools:
    self.configs[tool_name] = ToolEvolutionConfig(
        tool_name=tool_name,
        evolution_mode=True,
        max_generations=12,  # Full evolution (same as high-impact tools)
        tier="high",
        usage_frequency="high",
        failure_risk="medium",
        has_metrics=True,
        versionable_logic=True,
        critical=True,  # Core services are critical
    )

# Meta-services (should evolve but with caution)
meta_services = [
    "improvement_orchestrator",  # Can improve itself (meta-recursion)
]

for tool_name in meta_services:
    self.configs[tool_name] = ToolEvolutionConfig(
        tool_name=tool_name,
        evolution_mode=True,
        max_generations=8,  # Moderate evolution (more cautious)
        tier="high",
        usage_frequency="high",
        failure_risk="high",  # High risk if broken
        has_metrics=True,
        versionable_logic=True,
        critical=True,
    )
```

### 2. Service Code Location Mapping

**File**: `backend/services/improvement_orchestrator.py`

Update `_get_tool_code()` to handle services:

```python
async def _get_tool_code(self, tool_name: str) -> str:
    """Get tool or service code."""
    # Map service names to their file paths
    service_map = {
        "planner": "backend/services/planner.py",
        "differ": "backend/services/differ.py",
        "code_reviewer": "backend/services/code_reviewer.py",
        "test_runner": "backend/services/test_runner.py",
        "patcher": "backend/services/patcher.py",
        "self_healer": "backend/services/self_healer.py",
        "tool_generator": "backend/services/tool_generator.py",
        "improvement_orchestrator": "backend/services/improvement_orchestrator.py",
    }
    
    # Check if it's a service first
    if tool_name in service_map:
        file_path = service_map[tool_name]
    else:
        # Tool location (existing logic)
        file_path = f"backend/agent/tools/{tool_name}.py"
    
    # Read and return code...
```

### 3. Enable Orchestrator Self-Improvement

**File**: `backend/services/improvement_orchestrator.py`

Update CRITICAL_TOOLS handling to allow self-improvement:

```python
# Critical tools requiring approval (but can still be improved)
self.CRITICAL_TOOLS = [
    "self_healer",
    "tool_generator",
    "improvement_orchestrator",  # Can improve itself with approval
]

# Special handling for orchestrator self-improvement
async def _process_tool_improvement(self, tool_name: str, cycle_id: str):
    # ...
    if tool_name == "improvement_orchestrator":
        # Extra validation for self-improvement
        logger.warning(
            "⚠️  Self-improvement detected: Orchestrator attempting to improve itself. "
            "This is meta-recursion - proceed with caution."
        )
```

---

## The Complete Autonomy Chain

### End-to-End Pipeline

1. **User Intent** → LLM Agent receives request
2. **Plan** → Planner generates change plan
3. **Diff** → Differ generates unified diff
4. **Apply** → Patcher applies diff (in worktree)
5. **Test** → Test Runner executes tests
6. **Review** → Code Reviewer analyzes changes
7. **Commit** → (Optional: git commit)
8. **Improve** → Improvement Orchestrator evolves components

### Recursive Improvement

Each component can improve itself:

```
Improvement Orchestrator
  ├─ Improves Tools (read_file, code_search, etc.)
  ├─ Improves Services (planner, differ, etc.)
  └─ Improves Itself (meta-recursion) ✅
```

### Evolution Examples

**Tool Evolution**:
- `read_file` → Challenger variants → Best promoted → Next generation

**Service Evolution**:
- `planner` → Challenger variants → Better planning logic → Promoted
- `differ` → Challenger variants → Better diff quality → Promoted
- `code_reviewer` → Challenger variants → Better review insights → Promoted

**Meta-Recursion**:
- `improvement_orchestrator` → Challenger variants → Better selection logic → Promoted
  - This is the ultimate test: Can Elyndra improve the thing that improves everything?

---

## Architecture Principles

### 1. **Everything is Evolvable**
   - No "infrastructure" vs "tools" distinction
   - All components can be improved via Champion-Challenger

### 2. **Recursive Intelligence**
   - Components improve themselves
   - Orchestrator improves orchestrator
   - System becomes more capable over time

### 3. **Safety Through Approval Gates**
   - Critical components require approval
   - Meta-recursion (self-improvement) requires extra caution
   - Rollback mechanisms for failed improvements

### 4. **Metrics-Driven Evolution**
   - Track performance of all components
   - Use experience tracking to identify improvement opportunities
   - CMPP scoring for lineage-based selection

---

## Status: Current vs. Ideal

### Current State
- ✅ Tools can evolve (11 tools with evolution_mode=True)
- ✅ Self-healer can improve itself
- ✅ Tool generator creates evolvable tools
- ⚠️ Services NOT in evolution system
- ⚠️ Orchestrator NOT configured for self-improvement

### Ideal State
- ✅ All components (tools + services) are evolvable
- ✅ Orchestrator can improve itself (with approval)
- ✅ Complete autonomy chain: plan → diff → apply → test → review → improve
- ✅ Recursive intelligence: system improves system

---

## Next Steps

1. **Add services to tool_classifier** (planner, differ, code_reviewer, test_runner, etc.)
2. **Update _get_tool_code()** to handle service file paths
3. **Enable orchestrator self-improvement** (with extra safety checks)
4. **Test meta-recursion**: Can orchestrator improve itself?

**Result**: True recursive intelligence layer where Elyndra improves its entire stack, end-to-end.

