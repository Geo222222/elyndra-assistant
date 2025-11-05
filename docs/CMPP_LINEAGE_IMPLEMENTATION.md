# CMPP (Clade-Metaproductivity) Lineage Implementation

## Summary
Implemented lineage-based tool evolution with Clade-Metaproductivity (CMPP) scoring, tracking tool variants across 14 generations and preferring variants whose descendants perform well over time. This introduces decoupled expansion to avoid greedy short-term fixes.

---

## ✅ Changes Made

### 1. Lineage Tracker (`backend/services/lineage_tracker.py`)
**New Service**: Complete lineage tracking system

**Key Features**:
- **ToolVariant**: Tracks each variant with:
  - `variant_id`, `tool_name`, `generation` (0-13)
  - `parent_id`, `child_variants` (lineage structure)
  - `immediate_fitness` (current fitness)
  - `cmpp_score` (Clade-Metaproductivity)
  - `descendant_fitness_sum`, `descendant_count`

- **CMPP Calculation**:
  ```python
  CMPP = 0.3 * immediate_fitness +
         0.5 * avg_descendant_fitness +
         0.2 * best_descendant_fitness
  ```
  - Estimates potential by descendant performance, not just immediate gains
  - Recursively updates ancestor CMPP scores

- **Lineage Queries**:
  - `get_lineage()`: Get entire lineage tree
  - `get_descendants()`: Get all descendants
  - `get_cmpp_leaders()`: Get top variants by CMPP
  - `calculate_cmpp()`: Calculate and update CMPP

### 2. Enhanced Champion/Challenger Models
**File**: `backend/services/improvement_orchestrator.py`

**Champion Changes**:
- Added `variant_id`, `generation` (0-13), `parent_variant_id`, `cmpp_score`
- Root champions start at generation 0

**Challenger Changes**:
- Added `variant_id`, `generation`, `parent_variant_id` (champion's variant_id), `cmpp_score`
- Challengers increment generation from parent

### 3. Decoupled Expansion Selection
**Key Change**: Selection now uses **combined score** instead of immediate fitness

```python
combined_score = 0.7 * CMPP_score + 0.3 * immediate_fitness
```

**Rationale**:
- **70% CMPP**: Prefers variants with successful lineages (long-term potential)
- **30% Immediate**: Still considers current performance
- **Decoupled**: Avoids greedy short-term fixes that don't scale

### 4. 14-Generation Hierarchy
**HGM Approach**: Maximum 14 generations (0-13)

- Root champions: Generation 0
- Each promotion increments generation
- Tracks full lineage tree across generations
- CMPP propagates upward through ancestors

### 5. Lineage Integration Points

**When Creating Champion**:
- Creates root variant (gen 0) in lineage tracker
- Stores variant_id in Champion

**When Creating Challenger**:
- Creates variant in lineage tracker
- Sets parent to champion's variant_id
- Increments generation (min(generation + 1, 13))

**When Evaluating Challenger**:
- Updates fitness in lineage tracker
- Calculates CMPP score
- Propagates CMPP updates to ancestors

**When Promoting Challenger**:
- Challenger becomes new champion
- Lineage relationship preserved
- CMPP score carries forward

---

## 📊 CMPP Formula

### Calculation:
```python
CMPP = (
    0.3 * immediate_fitness +           # 30% current performance
    0.5 * average_descendant_fitness +  # 50% lineage average
    0.2 * best_descendant_fitness       # 20% best descendant
)
```

### If No Descendants:
- Returns `immediate_fitness * 0.5` (penalty for no lineage)
- Encourages exploration of variants that can spawn successful descendants

---

## 🔄 Decoupled Expansion

### Old Approach (Greedy):
```python
best_challenger = max(challengers, key=lambda c: c.fitness)
```
- Selects highest immediate fitness
- Risk: Short-term fixes that don't scale

### New Approach (Decoupled):
```python
best_challenger = max(
    challengers,
    key=lambda c: (
        0.7 * c.cmpp_score +    # Lineage potential
        0.3 * c.fitness          # Immediate performance
    )
)
```
- Selects based on lineage potential
- Prefers variants whose descendants perform well
- More robust than purely greedy improvements

---

## 🌳 Lineage Structure

```
Generation 0 (Root Champion)
  ├─ Generation 1 (Challenger A)
  │   ├─ Generation 2 (Descendant A1)
  │   └─ Generation 2 (Descendant A2)
  └─ Generation 1 (Challenger B)
      └─ Generation 2 (Descendant B1)
          └─ Generation 3 (Descendant B1-1)
```

**Example**:
- Champion at gen 0 has immediate_fitness = 0.5
- Challenger A at gen 1 has fitness = 0.6, no descendants yet → CMPP = 0.3
- Challenger B at gen 1 has fitness = 0.55, spawns B1 with fitness = 0.7
  - Challenger B's CMPP = 0.3*0.55 + 0.5*0.7 + 0.2*0.7 = 0.535
  - Even though immediate fitness is lower, CMPP is higher!

---

## 🎯 Benefits

1. **Long-term Optimization**: Tracks which variants spawn successful descendants
2. **Decoupled Expansion**: Avoids greedy short-term fixes
3. **Lineage Awareness**: System learns which improvement paths lead to long-term success
4. **Scalability**: Prefers improvements that create better future variants
5. **Robustness**: More resilient than pure greedy selection

---

## 📝 Example Flow

1. **Root Champion Created** (gen 0):
   - Variant created in lineage tracker
   - CMPP = 0.0 (no descendants yet)

2. **Challengers Generated** (gen 1):
   - Each challenger gets variant_id
   - Parent = champion's variant_id
   - Generation = 1

3. **Challengers Evaluated**:
   - Fitness calculated (immediate performance)
   - CMPP calculated (initially low, no descendants)
   - Fitness updated in lineage tracker

4. **Best Challenger Selected**:
   - Combined score = 0.7 * CMPP + 0.3 * fitness
   - May prefer challenger with lower immediate fitness but higher lineage potential

5. **Promotion**:
   - Challenger becomes new champion
   - Lineage relationship preserved
   - Future challengers will be gen 2

6. **CMPP Updates Over Time**:
   - As descendants are created and evaluated
   - Ancestor CMPP scores update recursively
   - System learns which lineages are most productive

---

## 🔧 Configuration

**Maximum Generations**: 14 (0-13)
- Set in `max_generations = 14`

**CMPP Weights**:
- Immediate fitness: 30%
- Average descendant: 50%
- Best descendant: 20%

**Selection Weights**:
- CMPP score: 70%
- Immediate fitness: 30%

---

**Status**: ✅ CMPP lineage tracking implemented with 14-generation hierarchy and decoupled expansion!






