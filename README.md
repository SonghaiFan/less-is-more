# Less Is More

**Empty first. Rebuild what is necessary. Reduce the user's work.**

[Read the skill](SKILL.md) · [Review template](references/review-template.md) · [Verification](references/verification.md) · [中文](README.zh-CN.md)

Less Is More is an agent skill for reviewing and refining UX. Set aside the current solution, derive the necessary capabilities from real user tasks, and then reconcile that baseline with the product. It is part of the Franklin tools collection, not a standalone app or a fixed visual theme.

## When to use it

- Review a crowded interface or a confusing flow.
- Decide which capabilities belong in a feature.
- Prototype a smaller solution while preserving accessibility, recovery and useful expert workflows.

An empty conceptual drawer does not authorize deleting code, data or required capabilities. The skill distinguishes observations, requirements and hypotheses, and reports checks as pass, fail or not tested.

## Install

Copy this folder into a skill directory supported by your agent. For a local Agent Skills setup, run from this checkout:

```sh
mkdir -p ~/.agents/skills/less-is-more
cp SKILL.md ~/.agents/skills/less-is-more/
cp -R references ~/.agents/skills/less-is-more/
```

Keep an existing customized installation before replacing it. The entry point is `SKILL.md`; the `references/` files provide the review template, principles and verification guidance. There is no runtime dependency or application build.

## Try it

> Use $less-is-more to review this settings flow. Start from what the person needs to accomplish, rebuild the smallest sufficient flow, then explain what returns, what stays outside, and what has actually been verified.

[Design rationale](references/skill-design-notes.md) explains the skill's history and boundaries. Its source observations are historical notes rather than claims of current upstream performance.
