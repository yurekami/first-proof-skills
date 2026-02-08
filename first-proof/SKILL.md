---
name: first-proof
description: Structures hard problem-solving into three stages (formulation, framework, execution) before implementation. Use when tackling complex algorithmic problems, debugging unclear root causes, or any task where jumping to code feels premature.
---

# First Proof: Three-Stage Problem Solving

Inspired by the "First Proof" paper (Abouzaid et al., 2026): most work jumps straight to execution. Research-level problems require formulation and framework first.

## Protocol

### Stage 1: Formulation

- Reformulate the problem in your own words (see `/comprehension-gate`)
- Challenge the problem statement: is this the right question, or a symptom of a deeper issue?
- Check the true distribution: is this representative of what's actually encountered, or artificial?

### Stage 2: Framework

- Survey existing approaches, patterns, prior art
- Build conceptual vocabulary: the novice-expert gap is not solving skill but richness of concepts with which to perceive the problem
- Bound the problem: what constraints simplify it? What is out of scope? (see `/scope-declare`)

### Stage 3: Execution

- Single clean attempt using the best framework from Stage 2
- Verify against the reformulation from Stage 1
- If it fails, characterize HOW it fails (see `/failure-autopsy`), then loop to the appropriate stage

## Anti-patterns

- **Skipping to Stage 3**: Writing code before understanding the problem
- **Iterative coaxing**: Tweaking a fundamentally wrong approach instead of rethinking
- **Conflating retrieval with reasoning**: See `/novelty-check`

> **The First Proof Principle**: The quality of a solution is bounded above by the quality of the question that produced it. No amount of execution excellence can compensate for solving the wrong problem.
