---
name: failure-autopsy
description: Classifies failure modes by depth and character to guide next steps. Goes beyond pass/fail to diagnose HOW something breaks. Use after failed tests, builds, or solution attempts, or during debugging sessions.
---

# Failure Autopsy

Don't just note that something failed. Characterize HOW it failed.

## Classification

**By depth:**
- **Surface** -- Wrong approach entirely (misunderstood problem class)
- **Structural** -- Right approach, wrong architecture
- **Logical** -- Right structure, flawed reasoning (off-by-one, missed edge case)
- **Subtle** -- Nearly correct, deep flaw (race condition, numerical instability)

**By character:**
- Knows start and end, struggles with the journey ("bad undergraduate")
- Gets stuck in loops, drifts to unrelated topics
- Presents incorrect solution with high confidence
- Correct intuition, flawed verification

## Protocol

1. **What exactly failed?** Specific input, expected vs actual behavior, divergence point.
2. **Classify** using the tables above. Rate proximity to correct (0-10).
3. **Root cause chain**: Trace back through causes until you find the real root.
4. **Which stage failed?** Map to formulation / framework / execution (see `/first-proof`).
5. **Lesson**: What would have prevented this? What does this reveal about our understanding?

## Key anti-pattern

**Shotgun debugging** -- trying random changes until something works, instead of diagnosing first.
