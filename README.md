# First Proof Skills

Six Claude Code skills extracted from the principles of the [First Proof](https://arxiv.org/abs/2602.05192) paper (Abouzaid, Blumberg, Hairer, Kileel, Kolda, Nelson, Spielman, Srivastava, Ward, Weinberger, Williams, 2026).

The paper presents a methodology for assessing AI systems on research-level mathematics. These skills distill its core insights into reusable problem-solving frameworks.

## Skills

| Skill | Description |
|-------|-------------|
| [`first-proof`](first-proof/SKILL.md) | Three-stage problem solving: formulation, framework, execution |
| [`comprehension-gate`](comprehension-gate/SKILL.md) | Reformulate problems before attempting solutions |
| [`novelty-check`](novelty-check/SKILL.md) | Distinguish genuine reasoning from pattern-matching retrieval |
| [`failure-autopsy`](failure-autopsy/SKILL.md) | Classify failure modes by depth and character |
| [`scope-declare`](scope-declare/SKILL.md) | Explicit boundary declarations (in/out of scope, limitations) |
| [`iterative-rigor`](iterative-rigor/SKILL.md) | Pilot-then-refine methodology |

## Installation

Copy any skill directory into `~/.claude/skills/`:

```bash
# Clone the repo
git clone https://github.com/yurekami/first-proof-skills.git

# Copy all skills
cp -r first-proof-skills/*/ ~/.claude/skills/

# Or copy individual skills
cp -r first-proof-skills/first-proof ~/.claude/skills/
```

Skills are auto-discovered by Claude Code -- no registration needed.

## The First Proof Principle

> The quality of a solution is bounded above by the quality of the question that produced it. No amount of execution excellence can compensate for solving the wrong problem.

## How They Connect

```
/first-proof              -- Master framework (stages 1-2-3)
  ├── /comprehension-gate  -- Gate for Stage 1 (understand before solving)
  ├── /novelty-check       -- Guard for Stage 3 (reasoning vs. recall)
  ├── /failure-autopsy     -- Diagnostic when Stage 3 fails
  ├── /scope-declare       -- Boundary-setting for all stages
  └── /iterative-rigor     -- Meta-process for refining the approach
```

## License

MIT
