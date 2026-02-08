---
name: iterative-rigor
description: Structures work into pilot-then-refine phases instead of attempting perfection on day one. Optimizes for learning before completeness. Use when starting new projects, designing test suites, making architectural decisions under uncertainty, or when requirements are evolving.
---

# Iterative Rigor

Ship a transparent pilot. Learn from it. Then build the rigorous version.

## Phases

### Phase 1: Pilot
- Start small: optimize for learning, not completeness
- Document what works, what doesn't, and what surprised you
- Acknowledge limitations explicitly (see `/scope-declare`)

### Phase 2: Structured
- Address gaps discovered in the pilot
- Formalize what worked into reproducible procedures
- Scale deliberately -- quality over quantity

### Phase 3: Refinement
- Evolve with changing conditions
- Expand scope gradually, removing artificial constraints
- Add regression coverage for each discovered failure

## Principles

**Scarcity principle**: Small-N, high-quality evaluation is more informative than large-N, low-quality. 10 expert-crafted test cases beat 1000 auto-generated ones.

**Conservatism principle**: A reproducible result is more valuable than an optimistic but unreproducible one. Try the clean approach first, then iterate.

**Hypothesis discipline**: Each iteration must have a clear hypothesis, a defined experiment, and a criterion for success or failure. Avoid undirected tinkering.

## Anti-patterns

- **Waterfall perfection**: Designing everything upfront before building anything
- **Pilot-only**: Running a pilot and never following up
- **Ignoring findings**: Running a pilot but not changing approach based on results
