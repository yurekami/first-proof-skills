---
name: novelty-check
description: Audits whether a solution comes from genuine reasoning or pattern-matching retrieval. Traces the source of each key decision. Use when reaching for a "standard" solution suspiciously quickly, reviewing AI-generated code, or when a solution "feels right" but the reasoning is unclear.
---

# Novelty Check

Distinguish retrieval from reasoning. Both are valid -- but know which you're doing.

## The Spectrum

1. **Pure retrieval** -- Recognized the exact problem, recalled the solution
2. **Adapted retrieval** -- Recognized a similar problem, adapted a known solution
3. **Compositional reasoning** -- Combined known techniques in a novel way
4. **First-principles derivation** -- Derived from axioms/constraints

## Quick Audit

For each key decision in your solution, state:

1. What you decided
2. Why (the reasoning chain, not just the conclusion)
3. Whether this reasoning is original or borrowed

## Counterfactual Test

**If you changed one key constraint, would your solution change?**

- YES: You're reasoning about the problem specifics. Good.
- NO: You may be applying a generic solution regardless of context. Investigate.

## Honest Outcomes

| Finding | Action |
|---------|--------|
| Retrieval | Acknowledge it. Cite the source. Verify it applies HERE. |
| Reasoning | Show the chain -- it should be auditable. |
| Unknown | Flag it: "I believe this works but cannot fully trace my reasoning." |
