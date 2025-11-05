# Champion-Challenger Improvement Strategy

## Why This Approach is Superior

### Your Original Plan (Good Foundation)
- ✅ Identifies problems automatically
- ✅ Generates improvements
- ✅ Applies and validates
- ❌ **Missing**: Systematic exploration vs exploitation
- ❌ **Missing**: Safety-first canary testing
- ❌ **Missing**: Mathematical rigor in selection

### Champion-Challenger Approach (Production-Grade)
- ✅ **Champion** = Current working version (safe default)
- ✅ **Challengers** = Multiple variants being tested (exploration)
- ✅ **Bandits** = Smart allocation of limited test resources
- ✅ **Canary Testing** = Validate in isolation before promoting
- ✅ **Hard Gates** = Non-negotiable safety constraints
- ✅ **MAP-Elites** = Exploration without breaking things

## Architecture Mapping

### What We Already Have ✅

1. **Experience Tracker** → `tool_usage(tool, ts, ok, latency_ms, err_code)`
2. **Tool Generator** → Can generate challengers (K variants)
3. **Self-Healer** → Can generate patches (challengers)
4. **Patcher** → Can apply to worktrees (canary testing)
5. **Evolutionary Algorithm** → Multi-candidate generation

### What We Need to Add 🔨

1. **Champion Registry** - Track current "champion" version per tool
2. **Challenger Generator** - Generate K variants with bandit allocation
3. **Canary Evaluator** - Test challengers in isolated worktrees
4. **Fitness Calculator** - Hard gates + weighted scoring
5. **Promotion Logic** - Promote challenger if beats champion
6. **Freeze Window** - Prevent churn (24h freeze after promotion)
7. **Rollback Monitor** - Auto-rollback if failure rate rises

## Implementation Plan

### Phase 1: Hard Gates + Fitness Module (Foundation)

**Why First**: Deterministic, testable, required for everything else

```python
# backend/services/fitness.py
class FitnessCalculator:
    """Calculate fitness with hard gates + weighted scoring."""
    
    def calculate(
        self,
        candidate: dict,
        baseline: dict,
    ) -> FitnessResult:
        """Calculate fitness with hard gates first."""
        # Hard Gates (must pass ALL)
        gates = {
            "tests_pass": candidate["test_pass_rate"] == 1.0,
            "no_outside_writes": candidate["no_outside_writes"],
            "paths_allowed": candidate["paths_allowed"],
            "max_files_respected": candidate["files_changed"] <= MAX_FILES,
            "max_hunks_respected": candidate["hunks_changed"] <= MAX_HUNKS,
            "no_regression": candidate["post_canary_regression"] == 0,
        }
        
        if not all(gates.values()):
            return FitnessResult(
                passed_gates=False,
                gates=gates,
                fitness=0.0,
            )
        
        # Score (maximize)
        delta_success = candidate["success_rate"] - baseline["success_rate"]
        delta_latency = -(candidate["p95_latency"] - baseline["p95_latency"]) / baseline["p95_latency"]
        diff_footprint = -candidate["diff_footprint"] / MAX_DIFF_FOOTPRINT
        
        fitness = (
            0.45 * delta_success +           # Most important: success rate improvement
            0.20 * delta_latency +           # Performance improvement
            0.10 * diff_footprint +           # Minimal changes (smaller diffs better)
            0.20 * candidate["test_pass_rate"] +  # All tests must pass
            0.05 * candidate["coverage_delta"] / 100  # Coverage improvement
        )
        
        return FitnessResult(
            passed_gates=True,
            gates=gates,
            fitness=fitness,
            components={
                "success_rate": 0.45 * delta_success,
                "latency": 0.20 * delta_latency,
                "diff_footprint": 0.10 * diff_footprint,
                "test_pass_rate": 0.20 * candidate["test_pass_rate"],
                "coverage": 0.05 * candidate["coverage_delta"] / 100,
            },
        )
```

### Phase 2: Champion-Challenger with UCB Bandit

**Why Second**: Cheap wins, proven algorithm, main improvement loop

```python
# backend/services/champion_challenger.py
class ChampionChallenger:
    """Champion-Challenger improvement with multi-armed bandit."""
    
    def __init__(self):
        self.bandit = UCB1Bandit()  # or ThompsonSamplingBandit()
        self.champions = {}  # tool_name -> Champion
        self.challengers = {}  # tool_name -> list[Challenger]
        self.fitness_calc = FitnessCalculator()
    
    async def run_cycle(self, tool_name: str) -> dict[str, Any]:
        """Run one champion-challenger cycle."""
        # Step 1: Get or create champion
        champion = await self._get_champion(tool_name)
        
        # Step 2: Generate K challengers if needed
        if tool_name not in self.challengers:
            self.challengers[tool_name] = await self._generate_challengers(
                tool_name,
                champion,
                k=EA_K,  # From config: EA_K=4
            )
        
        # Step 3: Allocate canary runs using bandit
        challengers = self.challengers[tool_name]
        allocations = self.bandit.allocate(
            arms=len(challengers),
            budget=EA_CANARY_RUNS * len(challengers),  # Total runs to allocate
        )
        
        # Step 4: Run canary evaluations
        results = []
        for challenger_idx, runs in enumerate(allocations):
            challenger = challengers[challenger_idx]
            
            for _ in range(runs):
                # Canary: /vcs/prepare → /ide/plan → /ide/diff → preview → /ide/apply → /run/tests
                result = await self._canary_evaluate(challenger, champion)
                results.append(result)
                
                # Update bandit with result
                self.bandit.update(
                    arm=challenger_idx,
                    reward=1.0 if result["fitness"] > champion["fitness"] else 0.0,
                )
        
        # Step 5: Find best challenger
        best_challenger = max(
            [c for c in challengers if c.get("fitness")],
            key=lambda c: c["fitness"],
            default=None,
        )
        
        # Step 6: Promote if beats champion by margin
        if best_challenger and best_challenger["fitness"] > champion["fitness"] + MARGIN:
            await self._promote_challenger(tool_name, best_challenger)
            return {"promoted": True, "challenger": best_challenger}
        
        return {"promoted": False, "champion_kept": True}
    
    async def _canary_evaluate(
        self,
        challenger: Challenger,
        champion: Champion,
    ) -> dict[str, Any]:
        """Evaluate challenger in isolated canary worktree."""
        # 1. Prepare worktree
        worktree = await self._prepare_worktree()
        
        # 2. Apply challenger diff
        result = await self._apply_challenger(worktree, challenger)
        
        # 3. Run tests
        test_result = await self._run_tests(worktree)
        
        # 4. Calculate fitness
        fitness_result = self.fitness_calc.calculate(
            candidate={
                "test_pass_rate": test_result["pass_rate"],
                "success_rate": challenger["estimated_success_rate"],
                "p95_latency": challenger["estimated_latency"],
                "diff_footprint": challenger["diff_size"],
                "files_changed": challenger["files_changed"],
                "hunks_changed": challenger["hunks_changed"],
                "no_outside_writes": result["no_outside_writes"],
                "paths_allowed": result["paths_allowed"],
                "post_canary_regression": 0,  # Will calculate later
            },
            baseline=champion["metrics"],
        )
        
        # 5. Update challenger
        challenger["fitness"] = fitness_result.fitness if fitness_result.passed_gates else 0.0
        challenger["test_results"] = test_result
        challenger["fitness_result"] = fitness_result
        
        return challenger
```

### Phase 3: Multi-Armed Bandit Implementation

```python
# backend/services/bandit.py
class UCB1Bandit:
    """Upper Confidence Bound 1 bandit algorithm."""
    
    def __init__(self):
        self.counts = {}  # arm -> count
        self.values = {}  # arm -> average reward
        self.total_pulls = 0
    
    def allocate(self, arms: int, budget: int) -> list[int]:
        """Allocate pulls among arms."""
        allocations = [0] * arms
        
        # Initialize each arm with at least 1 pull
        for i in range(min(arms, budget)):
            allocations[i] = 1
            self.counts[i] = 1
            self.values[i] = 0.0  # Will be updated after first pull
        
        remaining = budget - sum(allocations)
        self.total_pulls = sum(allocations)
        
        # Allocate remaining using UCB1
        for _ in range(remaining):
            # Calculate UCB for each arm
            ucb_scores = []
            for i in range(arms):
                if i not in self.counts:
                    ucb_scores.append(float('inf'))  # Unpulled arm
                else:
                    exploitation = self.values[i]
                    exploration = math.sqrt(2 * math.log(self.total_pulls) / self.counts[i])
                    ucb_scores.append(exploitation + exploration)
            
            # Pull best arm
            best_arm = max(range(arms), key=lambda i: ucb_scores[i])
            allocations[best_arm] += 1
            self.counts[best_arm] = allocations[best_arm]
            self.total_pulls += 1
        
        return allocations
    
    def update(self, arm: int, reward: float) -> None:
        """Update arm with reward."""
        if arm not in self.counts:
            self.counts[arm] = 0
            self.values[arm] = 0.0
        
        # Update average reward
        n = self.counts[arm]
        old_value = self.values[arm]
        self.values[arm] = ((n - 1) * old_value + reward) / n
```

### Phase 4: Canary → Golden Worktree Promotion

```python
# backend/services/worktree_manager.py (extend existing)
class WorktreeManager:
    async def create_canary_worktree(
        self,
        base_branch: str,
        plan_id: str,
    ) -> dict[str, Any]:
        """Create isolated canary worktree for testing."""
        # Same as create_worktree but marked as canary
        worktree = await self.create_worktree(
            project_root=".",
            base_branch=base_branch,
            plan_id=f"canary_{plan_id}",
        )
        worktree["type"] = "canary"
        return worktree
    
    async def promote_canary_to_golden(
        self,
        canary_worktree: str,
        plan_id: str,
    ) -> dict[str, Any]:
        """Promote successful canary to golden (production) worktree."""
        # Apply canary changes to main worktree
        # This is the "promotion" step
        pass
```

### Phase 5: Configuration

```python
# backend/services/config.py (add to Settings)
class Settings(BaseSettings):
    # ... existing fields ...
    
    # Improvement Orchestrator
    feature_improver: bool = Field(default=False, alias="FEATURE_IMPROVER")
    
    # Champion-Challenger
    ea_mode: str = Field(default="champion_challenger", alias="EA_MODE")  # alt: map_elites
    ea_k: int = Field(default=4, alias="EA_K")  # Number of challengers
    ea_canary_runs: int = Field(default=3, alias="EA_CANARY_RUNS")  # Min evidence per challenger
    ea_min_fitness: float = Field(default=0.15, alias="EA_MIN_FITNESS")
    ea_max_files_changed: int = Field(default=5, alias="EA_MAX_FILES_CHANGED")
    ea_max_diff_hunks: int = Field(default=40, alias="EA_MAX_DIFF_HUNKS")
    ea_freeze_hours: int = Field(default=24, alias="EA_FREEZE_HOURS")
    ea_rollback_threshold: float = Field(default=0.02, alias="EA_ROLLBACK_THRESHOLD")  # +2% abs
    
    # Bandit
    bandit_algorithm: str = Field(default="ucb1", alias="BANDIT")  # alt: thompson
    
    # Meta-optimization
    meta_optimizer: str = Field(default="cmaes", alias="META_OPT")  # alt: pbt
```

## Data Logging Requirements

```python
# backend/services/experience_tracker.py (extend)
async def log_candidate(
    self,
    candidate_id: str,
    tool_name: str,
    prompt_hash: str,
    context_hash: str,
    diff_sha: str,
    canary_stats: dict,
    fitness: float,
) -> None:
    """Log candidate for reproducibility."""
    await store_memory(
        kind="improvement_candidate",
        tags=["candidate", f"tool:{tool_name}"],
        content={
            "candidate_id": candidate_id,
            "tool_name": tool_name,
            "prompt_hash": prompt_hash,
            "context_hash": context_hash,
            "diff_sha": diff_sha,
            "canary_stats": canary_stats,
            "fitness": fitness,
            "timestamp": datetime.utcnow().isoformat(),
        },
        pinned=True,
    )

async def log_decision(
    self,
    cycle_id: str,
    decision: str,  # "accepted", "rejected", "rollback"
    reason: str,
    thresholds: dict,
) -> None:
    """Log decision for audit trail."""
    await store_memory(
        kind="improvement_decision",
        tags=["decision", f"cycle:{cycle_id}"],
        content={
            "cycle_id": cycle_id,
            "decision": decision,
            "reason": reason,
            "thresholds": thresholds,
            "timestamp": datetime.utcnow().isoformat(),
        },
        pinned=True,
    )
```

## Why This Approach Wins

### 1. **Safety First**
- Hard gates prevent breaking changes
- Canary testing isolates risk
- Automatic rollback on degradation

### 2. **Exploit vs Explore Explicit**
- **Champion-Challenger** = Exploitation (improve what works)
- **MAP-Elites** = Exploration (try new approaches)
- **Bandits** = Smart resource allocation

### 3. **Mathematical Rigor**
- UCB1/Thompson Sampling proven algorithms
- Fitness function is measurable and reproducible
- Hard gates prevent hand-wavy acceptance

### 4. **Production-Ready**
- Freeze windows prevent churn
- Approval gates for critical components
- Comprehensive logging for reproducibility

### 5. **Scales**
- Same orchestration works for local Ollama and remote LLMs
- Canary testing scales independently
- Bandits adapt to resource constraints

## Next Steps

1. **Implement Fitness Calculator** (hard gates + scoring)
2. **Implement UCB1 Bandit** (resource allocation)
3. **Implement Champion-Challenger** (main loop)
4. **Add Canary Testing** (safety)
5. **Add Freeze Windows** (prevent churn)
6. **Add Rollback Monitor** (safety net)

This is production-grade self-evolution. Let's build it!

