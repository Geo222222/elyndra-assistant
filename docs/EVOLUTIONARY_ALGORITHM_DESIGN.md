# Evolutionary Algorithm for Patch Generation

## Overview

Instead of generating a single fix, the system now uses an **evolutionary algorithm** to:
1. Generate multiple candidate solutions
2. Evaluate each on multiple criteria
3. Evolve through generations, refining the best solutions
4. Return the best overall solution

## How It Works (Like I Approach Fixes)

### My Approach
When I fix code, I:
1. **Try multiple approaches** - I think of different ways to fix it
2. **Evaluate each approach** - I consider:
   - Does it fix the error? (Correctness)
   - Is it minimal? (Minimality)
   - Is it good code? (Quality)
3. **Pick the best** - I choose the solution that balances all factors
4. **Refine if needed** - If the first attempt isn't perfect, I refine it

### The Evolutionary Algorithm

**Generation 0: Initial Population**
- Generate 5 different candidate patches using varied prompts:
  1. **Minimal changes** - "Make ONLY minimal changes"
  2. **Correctness + Quality** - "Ensure correctness and best practices"
  3. **Preserve style** - "Match existing style exactly"
  4. **Original prompt** - Standard approach
  5. **Explicit constraints** - "Do NOT modify unrelated code"
  6. **Balanced approach** - "Fix correctly, minimal, but improve quality"
  7. **Learn from examples** - "Follow patterns from codebase"

**Evaluation: Fitness Scoring**
Each candidate is scored on three dimensions:

1. **Correctness (50% weight)**
   - Does it fix the error?
   - For ImportError: Does it fix import and usage?
   - For TypeError: Does it add missing arguments?
   - Instant fail: Contains placeholder text

2. **Minimality (30% weight)**
   - Fewer changes = better
   - Fewer hunks = better (related changes)
   - Changes close to error line = better
   - Penalties for:
     - Multiple unrelated hunks
     - Changes far from error
     - Too many lines changed

3. **Quality (20% weight)**
   - Uses keyword arguments? (+0.2)
   - Updates outdated comments? (+0.1)
   - Penalties for:
     - Format-only changes (-0.5)
     - Very long lines (-0.1)

**Fitness = (Correctness × 0.5) + (Minimality × 0.3) + (Quality × 0.2)**

**Evolution (Generations 1-3)**
1. **Select best candidates** (top 50%, elitism)
2. **Mutate/Refine** - Generate refined versions:
   - Use feedback from best candidate
   - Create refinement prompts
   - Generate new variants
3. **Keep best** (elitism - best solution always survives)
4. **Repeat** for 3 generations

**Result**
- Returns the best candidate with highest fitness score
- Includes detailed scores for transparency

## Benefits

### 1. **No Artificial Limits**
- The system can try multiple approaches
- Not constrained to a single solution
- Explores solution space

### 2. **Best Solution Selection**
- Evaluates on multiple criteria
- Balances correctness, minimality, and quality
- Picks the best, not just the first

### 3. **Learning and Improvement**
- Each generation learns from previous
- Refines based on what worked
- Converges on optimal solution

### 4. **Diversity**
- Different prompt variations explore different solution spaces
- Prevents getting stuck in local optima
- Increases chance of finding best solution

## Example Flow

**Problem**: `TypeError: build_graph() missing 1 required argument: 'project_root'`

**Generation 0** (5 candidates):
1. Candidate A: `build_graph(project_root)` - ✅ Correct, ✅ Minimal, ⚠️ Quality (no keyword)
2. Candidate B: `build_graph(project_root=project_root)` - ✅ Correct, ✅ Minimal, ✅ Quality
3. Candidate C: Reformats return statement - ✅ Correct, ❌ Minimal (unrelated changes)
4. Candidate D: `build_graph()` (broken) - ❌ Correct
5. Candidate E: `build_graph(project_root=project_root)` + removes comment - ✅ Correct, ✅ Minimal, ✅ Quality

**Fitness Scores**:
- A: 0.85 (correctness: 1.0, minimality: 1.0, quality: 0.3)
- B: 0.95 (correctness: 1.0, minimality: 1.0, quality: 0.7)
- C: 0.65 (correctness: 1.0, minimality: 0.4, quality: 0.5)
- D: 0.10 (correctness: 0.0, minimality: 1.0, quality: 0.5)
- E: 1.00 (correctness: 1.0, minimality: 1.0, quality: 1.0)

**Generation 1**:
- Select: B (0.95) and E (1.00)
- Mutate/Refine B and E
- Keep E as best

**Generation 2-3**:
- Continue refining
- Best candidate (E) wins with fitness 1.00

**Result**: Candidate E - correct, minimal, high quality

## Implementation Details

### Prompt Variations
Different prompts encourage different solution strategies:
- **Minimal**: Emphasizes making smallest change
- **Quality**: Emphasizes best practices
- **Style**: Emphasizes matching existing code
- **Balanced**: Tries to do all three

### Mutation Strategy
Instead of genetic crossover (complex for diffs), we use:
- **Refinement prompts** - Give feedback to LLM about what to improve
- **Guided generation** - Use best candidate as example
- **Temperature variation** - Slightly increase temperature for diversity

### Fitness Calculation
The fitness function is what I use mentally:
- First: Does it work? (Correctness)
- Second: Is it minimal? (Minimality)
- Third: Is it good code? (Quality)

This matches my prioritization when fixing code.

## Advantages Over Single-Shot

1. **Handles edge cases better** - Multiple tries find solutions single-shot misses
2. **Balances trade-offs** - Finds solutions that balance all criteria
3. **Improves over time** - Generations refine solutions
4. **Transparent** - Shows fitness scores, allows inspection
5. **No arbitrary limits** - Explores full solution space

## Future Enhancements

1. **Adaptive population size** - Increase for complex errors
2. **Dynamic generations** - More generations for difficult problems
3. **Crossover** - Combine good parts from different solutions
4. **Specialized mutations** - Error-type-specific refinement strategies
5. **Test-based fitness** - Actually apply and test patches
6. **Learning from history** - Remember what worked for similar errors

