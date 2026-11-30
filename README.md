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

Use Node.js 22.20 or later and the [Skills CLI](https://github.com/vercel-labs/skills). From the project where you want to use the skill:

```sh
npx skills add SonghaiFan/less-is-more --skill less-is-more
```

The CLI selects the supported agent and installs the skill with its references. To install for Codex across projects:

```sh
npx skills add SonghaiFan/less-is-more --skill less-is-more --agent codex --global
```

This repository is private. Authenticate Git or GitHub CLI with an account that has access; for example, run `gh auth login` first. The installer uses that existing repository authentication.

Check what is available, then update an installed copy when needed:

```sh
npx skills add SonghaiFan/less-is-more --list
npx skills update less-is-more
```

For a global installation, use `npx skills update less-is-more --global`. The repository's root `SKILL.md` is the installable entry point, and `references/` travels with it. No npm package publication or application build is needed.

### Manual installation

To copy the skill from a local checkout:

```sh
mkdir -p ~/.agents/skills/less-is-more
cp SKILL.md ~/.agents/skills/less-is-more/
cp -R references ~/.agents/skills/less-is-more/
```

Keep an existing customized installation before replacing it. The reference files provide the review template, principles and verification guidance.

## Try it

> Use $less-is-more to review this settings flow. Start from what the person needs to accomplish, rebuild the smallest sufficient flow, then explain what returns, what stays outside, and what has actually been verified.

[Design rationale](references/skill-design-notes.md) explains the skill's history and boundaries. Its source observations are historical notes rather than claims of current upstream performance.

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.svg" width="32" height="32" alt="her-os" title="her-os" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.svg" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.svg" width="32" height="32" alt="Token Flow" title="Token Flow" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.svg" width="32" height="32" alt="Aboard" title="Aboard" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.svg" width="32" height="32" alt="ROC" title="ROC" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.svg" width="32" height="32" alt="Structured Text" title="Structured Text · local package" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.svg" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></a>
</p>

<p align="center"><a href="https://github.com/SonghaiFan/rea">REA</a> · <a href="https://github.com/SonghaiFan/franklin-comments">Franklin Comments</a> · <a href="https://github.com/SonghaiFan/obsidian-blog-publisher">Obsidian Blog Publisher</a></p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
