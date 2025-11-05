# Improvement Orchestrator: Deep Dive

## What is the Improvement Orchestrator?

The **Improvement Orchestrator** is the "conductor" that coordinates all the self-improvement pieces into a seamless, autonomous system. Think of it as the missing link that transforms your existing capabilities into a fully self-evolving system.

### The Problem It Solves

You currently have:
- ✅ **Experience Tracker**: Knows which tools are failing
- ✅ **Feedback Loop**: Knows what's wrong with them
- ✅ **Tool Generator**: Can create better versions
- ✅ **Self-Healer**: Can fix bugs
- ✅ **Patcher**: Can apply fixes

**But they're disconnected!** Right now:
- Experience Tracker finds problems but doesn't fix them
- Feedback Loop suggests improvements but doesn't apply them
- Tool Generator can create better tools but doesn't register them automatically
- Self-Healer fixes bugs but doesn't know which tools need fixing

The Orchestrator **connects them all** into an autonomous improvement cycle.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│           Improvement Orchestrator                       │
│  (The Conductor - Coordinates Everything)                │
└─────────────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Experience  │  │   Feedback   │  │   Tool       │
│   Tracker    │→ │    Loop      │→ │  Generator   │
│              │  │              │  │              │
│ - Finds      │  │ - Evaluates  │  │ - Creates    │
│   problems   │  │   problems   │  │   better     │
│              │  │ - Suggests   │  │   tools      │
└──────────────┘  └──────────────┘  └──────────────┘
        │               │               │
        └───────────────┼───────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │  Self-Healer    │
              │                 │
              │ - Generates     │
              │   patches       │
              │ - Validates     │
              └─────────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │  Patcher         │
              │                 │
              │ - Applies       │
              │   changes       │
              │ - Validates     │
              └─────────────────┘
```

## Detailed Workflow

### Phase 1: Discovery
**What it does**: Finds tools that need improvement

```python
# Step 1: Query Experience Tracker for opportunities
opportunities = await experience_tracker.identify_improvement_opportunities(
    min_executions=10,        # Tool must have at least 10 uses
    min_failure_rate=0.2,     # At least 20% failure rate
)

# Example result:
[
    {
        "tool_name": "read_file",
        "total_executions": 150,
        "failure_rate": 0.25,  # 25% failures
        "success_rate": 0.75,
        "common_errors": [
            "FileNotFoundError",
            "PermissionError",
        ],
    },
    {
        "tool_name": "code_search",
        "total_executions": 50,
        "failure_rate": 0.35,  # 35% failures
        "success_rate": 0.65,
        "common_errors": [
            "TimeoutError",
            "InvalidQueryError",
        ],
    },
]
```

**Why this matters**: Instead of randomly checking tools, it focuses on ones with real problems.

### Phase 2: Analysis
**What it does**: Deep dive into why tools are failing

```python
# Step 2: Evaluate each opportunity with Feedback Loop
for opportunity in opportunities:
    feedback = await feedback_loop.evaluate_tool_performance(
        tool_name=opportunity['tool_name']
    )
    
    # Example feedback:
    {
        "tool_name": "read_file",
        "status": "needs_improvement",  # or "critical", "good", "excellent"
        "success_rate": 0.75,
        "failure_rate": 0.25,
        "average_execution_time": 2.3,  # seconds
        "common_errors": [
            "FileNotFoundError: File does not exist",
            "PermissionError: Access denied",
        ],
        "recommendations": [
            {
                "priority": "high",
                "action": "improve_error_handling",
                "reason": "High failure rate (25%)",
            },
            {
                "priority": "medium",
                "action": "address_common_errors",
                "errors": ["FileNotFoundError", "PermissionError"],
            },
        ],
    }
```

**Why this matters**: It doesn't just know a tool is failing - it knows **why** and **what to fix**.

### Phase 3: Improvement Generation
**What it does**: Creates better versions of failing tools

#### Option A: Refine Existing Tool (Evolutionary Approach)
```python
# Get current tool code
current_code = await _get_tool_code("read_file")

# Use Tool Generator to refine it
improved_code = await feedback_loop.refine_tool(
    tool_name="read_file",
    current_code=current_code,
    issues=[
        "High failure rate (25%)",
        "FileNotFoundError not handled properly",
        "PermissionError not handled properly",
    ],
)

# Tool Generator uses evolutionary algorithm:
# - Generates 5 candidate improvements
# - Evolves through 3 generations
# - Returns best improved version (fitness > 0.7)
```

#### Option B: Generate Patch (Patch-Based Approach)
```python
# Use Self-Healer to generate improvement patch
test_failure = {
    "test": "improve_read_file",
    "file": "backend/agent/tools/fs_reader.py",
    "error": "Improve read_file tool: High failure rate (25%). Common errors: FileNotFoundError, PermissionError",
    "line": 1,
}

heal_result = await run_heal(
    project_root=".",
    test_failures=[test_failure],
)

# Self-Healer generates patch using evolutionary algorithm:
# - Extracts full context of read_file function
# - Finds all usages
# - Generates 5 patch candidates
# - Evolves through 3 generations
# - Returns best patch
```

**Why both approaches?**
- **Refinement**: Better for complete rewrites or major improvements
- **Patches**: Better for targeted fixes or incremental improvements

### Phase 4: Validation
**What it does**: Makes sure improvements are actually better

```python
# Step 4: Validate improvement before applying
validation_result = await _validate_improvement(
    tool_name="read_file",
    improved_code=improved_code,  # or patch
    current_code=current_code,
)

# Validation checks:
# 1. Syntax validation - does it compile?
# 2. Unit tests - do tests pass?
# 3. Integration tests - does it work with other tools?
# 4. Performance test - is it faster?
# 5. Error handling - does it handle errors better?
```

**Why this matters**: Prevents breaking changes and ensures improvements are real.

### Phase 5: Application
**What it does**: Applies the improvement safely

```python
# Step 5: Apply improvement using Patcher
from backend.services.patcher import get_patcher
patcher = get_patcher()

# Generate unified diff
diff = _generate_diff(current_code, improved_code)

# Apply patch
result = patcher.apply_patch(
    plan_id=f"improve_{tool_name}_{timestamp}",
    worktree_path=".",
    diffs={
        f"backend/agent/tools/{tool_name}.py": diff,
    },
)

# Patcher:
# - Validates file paths
# - Checks for conflicts
# - Applies diff safely
# - Returns result with applied files and rejected hunks
```

**Why this matters**: Uses proven patching mechanism with safety checks.

### Phase 6: Verification
**What it does**: Confirms improvement actually helped

```python
# Step 6: Verify improvement worked
verification = await _verify_improvement(
    tool_name="read_file",
    result=result,
)

# Verification:
# 1. Re-run tests - do they pass?
# 2. Check success rate - has it improved?
# 3. Check performance - is it faster?
# 4. Monitor for errors - are there fewer errors?

if verification["success"]:
    logger.info(f"✅ Improvement verified for {tool_name}")
    logger.info(f"   Success rate: {verification['before']:.1%} → {verification['after']:.1%}")
    logger.info(f"   Performance: {verification['before_time']:.2f}s → {verification['after_time']:.2f}s")
else:
    # Rollback if verification fails
    await _rollback_improvement(tool_name, result)
```

**Why this matters**: Ensures improvements actually improve, not just change.

### Phase 7: Rollback (Safety Net)
**What it does**: Reverts if something goes wrong

```python
# If validation or verification fails, rollback
if not verification["success"]:
    await _rollback_improvement(tool_name, result)
    
    # Rollback:
    # 1. Revert file to previous version
    # 2. Restore tool in registry
    # 3. Log rollback reason
    # 4. Continue with next tool (don't fail entire cycle)
```

**Why this matters**: Failures don't cascade - one bad improvement doesn't break everything.

## Complete Example Flow

Let's trace through a complete improvement cycle:

### Tool: `read_file` (failing tool)

**Step 1: Discovery**
```python
# Orchestrator finds:
{
    "tool_name": "read_file",
    "total_executions": 150,
    "failure_rate": 0.25,  # 25% failure rate
}
```

**Step 2: Analysis**
```python
# Feedback Loop identifies:
{
    "status": "needs_improvement",
    "common_errors": [
        "FileNotFoundError: File does not exist",
        "PermissionError: Access denied",
    ],
    "recommendations": [
        {
            "priority": "high",
            "action": "improve_error_handling",
        },
    ],
}
```

**Step 3: Improvement Generation**
```python
# Tool Generator creates improved version:
# BEFORE:
async def read_file(path: str) -> dict:
    """Read a file."""
    with open(path, 'r') as f:
        return {"content": f.read(), "source": "read_file"}

# AFTER (improved):
async def read_file(path: str) -> dict:
    """Read a file with proper error handling."""
    try:
        # Validate path exists
        path_obj = Path(path)
        if not path_obj.exists():
            return {"error": f"File not found: {path}", "source": "read_file"}
        
        # Check permissions
        if not path_obj.is_file():
            return {"error": f"Not a file: {path}", "source": "read_file"}
        
        with open(path, 'r') as f:
            content = f.read()
            return {"content": content, "source": "read_file"}
    
    except PermissionError as e:
        return {"error": f"Permission denied: {path}", "source": "read_file"}
    except Exception as e:
        return {"error": str(e), "source": "read_file"}
```

**Step 4: Validation**
```python
# Validation passes:
- ✅ Syntax: Valid Python
- ✅ Tests: All tests pass
- ✅ Error handling: Handles FileNotFoundError and PermissionError
- ✅ Performance: Similar speed (2.1s vs 2.3s)
```

**Step 5: Application**
```python
# Patch applied:
{
    "applied_files": ["backend/agent/tools/fs_reader.py"],
    "rejected_hunks": [],
    "stats": {
        "additions": 12,
        "deletions": 2,
    },
}
```

**Step 6: Verification**
```python
# After 50 more uses:
{
    "before": {
        "success_rate": 0.75,
        "failure_rate": 0.25,
    },
    "after": {
        "success_rate": 0.94,  # Improved!
        "failure_rate": 0.06,   # Much better!
    },
    "improvement": True,
}
```

**Step 7: Success**
```python
# Orchestrator logs:
"✅ Successfully improved read_file tool"
"   Success rate: 75% → 94% (+19%)"
"   Failure rate: 25% → 6% (-19%)"
"   Improvement verified and committed"
```

## Safety Mechanisms

### 1. **Sandbox Validation**
All file operations happen in worktrees (isolated environments):
```python
# Patcher validates worktree is in sandbox
if not _is_in_sandbox(worktree_path):
    raise ValueError("Worktree path outside sandbox")
```

### 2. **Pre-Application Validation**
Every improvement is validated before application:
```python
# Must pass all validation checks
if not all([
    syntax_valid(improved_code),
    tests_pass(improved_code),
    performance_acceptable(improved_code),
    error_handling_improved(improved_code),
]):
    # Don't apply
    return {"applied": False, "reason": "Validation failed"}
```

### 3. **Post-Application Verification**
Every improvement is verified after application:
```python
# Must show measurable improvement
if verification["success_rate"] <= baseline["success_rate"]:
    # No improvement - rollback
    await _rollback_improvement(tool_name, result)
```

### 4. **Automatic Rollback**
If anything goes wrong, automatic rollback:
```python
# Rollback on:
# - Validation failure
# - Verification failure
# - Runtime errors
# - Performance degradation
```

### 5. **Rate Limiting**
Prevents too many improvements at once:
```python
# Max improvements per cycle
MAX_IMPROVEMENTS_PER_CYCLE = 5

# Minimum time between improvements
MIN_TIME_BETWEEN_IMPROVEMENTS = 60  # seconds
```

### 6. **Approval Gates** (Optional)
For critical tools, require approval:
```python
# Critical tools require approval
CRITICAL_TOOLS = ["self_healer", "tool_generator", "improvement_orchestrator"]

if tool_name in CRITICAL_TOOLS:
    # Require manual approval before applying
    await _request_approval(tool_name, improvement)
```

## Implementation Details

### Core Class Structure

```python
class ImprovementOrchestrator:
    """Orchestrates continuous system improvement."""
    
    def __init__(self):
        self.experience_tracker = get_experience_tracker()
        self.feedback_loop = get_feedback_loop()
        self.tool_generator = get_tool_generator()
        self.patcher = get_patcher()
        self.test_runner = get_test_runner()
        
    async def run_improvement_cycle(self) -> dict[str, Any]:
        """Run one complete improvement cycle."""
        # 1. Discovery
        opportunities = await self._discover_opportunities()
        
        # 2. Prioritize
        prioritized = self._prioritize_opportunities(opportunities)
        
        # 3. Process each opportunity
        improvements = []
        for opp in prioritized[:MAX_IMPROVEMENTS_PER_CYCLE]:
            improvement = await self._process_opportunity(opp)
            if improvement:
                improvements.append(improvement)
        
        return {
            "cycle_id": str(uuid.uuid4()),
            "opportunities_found": len(opportunities),
            "improvements_applied": len(improvements),
            "improvements": improvements,
        }
    
    async def _process_opportunity(self, opportunity: dict) -> dict[str, Any] | None:
        """Process a single improvement opportunity."""
        try:
            # 1. Analyze
            feedback = await self._analyze_tool(opportunity)
            
            # 2. Generate improvement
            improvement = await self._generate_improvement(opportunity, feedback)
            
            # 3. Validate
            if not await self._validate_improvement(improvement):
                return None
            
            # 4. Apply
            result = await self._apply_improvement(improvement)
            
            # 5. Verify
            verification = await self._verify_improvement(opportunity, result)
            
            if verification["success"]:
                return {
                    "tool_name": opportunity["tool_name"],
                    "improvement": "applied",
                    "verification": verification,
                }
            else:
                # Rollback
                await self._rollback_improvement(opportunity["tool_name"], result)
                return None
                
        except Exception as e:
            logger.error(f"Failed to process opportunity for {opportunity['tool_name']}: {e}")
            return None
```

## Use Cases

### Use Case 1: Automatic Tool Improvement
**Scenario**: `code_search` tool has 30% failure rate

**What Orchestrator does**:
1. Discovers `code_search` needs improvement (30% failure rate)
2. Analyzes - finds it's timing out on complex queries
3. Generates improved version with timeout handling
4. Validates - all tests pass
5. Applies - patches applied
6. Verifies - success rate improves to 92%
7. Success - improvement committed

### Use Case 2: Performance Optimization
**Scenario**: `read_file` tool is slow (avg 5s)

**What Orchestrator does**:
1. Discovers performance issue
2. Analyzes - finds it's reading entire file into memory
3. Generates improved version with streaming
4. Validates - tests pass, performance improved
5. Applies - patch applied
6. Verifies - avg time reduced to 1.2s
7. Success - improvement committed

### Use Case 3: Error Handling Enhancement
**Scenario**: Multiple tools failing with unhandled exceptions

**What Orchestrator does**:
1. Discovers multiple tools with error handling issues
2. Prioritizes - starts with highest failure rate
3. Generates improvements with comprehensive error handling
4. Validates - all tests pass, error handling improved
5. Applies - patches applied one by one
6. Verifies - error rate drops from 25% to 5%
7. Success - all improvements committed

## Benefits

### 1. **Autonomous Operation**
- No manual intervention needed
- Runs continuously in background
- Self-monitoring and self-improving

### 2. **Data-Driven**
- Makes decisions based on actual usage data
- Focuses on real problems, not hypothetical ones
- Measures improvement objectively

### 3. **Safe**
- Multiple validation layers
- Automatic rollback on failure
- Rate limiting and approval gates

### 4. **Incremental**
- Small, focused improvements
- Validated before committing
- Compound over time

### 5. **Transparent**
- Logs all decisions
- Tracks improvements over time
- Shows measurable results

## Next Steps

The Orchestrator is the **foundation** for self-evolution:

1. **Start Simple**: Basic improvement cycle for tools
2. **Add Self-Modification**: Extend to improve own services
3. **Add Meta-Improvement**: Optimize own algorithms
4. **Add Evolution Loop**: Fully autonomous continuous improvement

Once the Orchestrator is working, you have a **complete self-improving system**.

