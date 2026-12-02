<h1 align="center">Less Is More</h1>

<p align="center"><b>Agent skill for first-principles UX review and minimal-flow reconstruction using the empty-drawer method.</b></p>

<p align="center">基于“清空抽屉法”的 Agent Skill，用于第一性原理 UX 评审与最小可用流程重建。</p>

<p align="center"><a href="SKILL.md">SKILL.md</a> · <a href="references/review-template.md">Review Template / 评审模板</a> · <a href="references/verification.md">Verification / 验证指南</a> · <a href="https://github.com/SonghaiFan/less-is-more/issues">Issues</a></p>

Less Is More is a Markdown-only agent skill for auditing crowded interfaces, deriving necessary capabilities from real user tasks, and reconciling minimal prototypes with production constraints. It is a conceptual UX review discipline—not a standalone app, fixed visual theme, or permission to delete required code or capabilities.

Less Is More 是一个纯 Markdown 编写的 Agent Skill，用于评审拥挤界面、从真实用户任务推导必要能力，并将最小原型与产品现实约束对齐。它是一套概念层面的 UX 评审方法，并非独立应用、固定视觉主题，也不授权直接删除必要代码或能力。

## Quick Start / 本地运行

Prerequisites: Node.js 22.20+ with the [Skills CLI](https://github.com/vercel-labs/skills), plus authenticated Git/GitHub access (e.g., `gh auth login`) because this repository is private.

前置环境：Node.js 22.20+、[Skills CLI](https://github.com/vercel-labs/skills)，以及已认证的 Git/GitHub 访问权限（如先执行 `gh auth login`，因当前仓库为私有）。

```bash
# Install into the current project
npx skills add SonghaiFan/less-is-more --skill less-is-more

# Or install globally for Codex
npx skills add SonghaiFan/less-is-more --skill less-is-more --agent codex --global
```

Manual installation from a local checkout (no build or npm publish step required):

从本地仓库手动安装（无需构建或发布 npm 包）：

```bash
mkdir -p ~/.agents/skills/less-is-more
cp SKILL.md ~/.agents/skills/less-is-more/
cp -R references ~/.agents/skills/less-is-more/
```

Invoke the installed skill in an agent session via `$less-is-more` to audit a flow, derive the smallest sufficient design, and report pass/fail/not-tested checks.

安装后在 Agent 会话中通过 `$less-is-more` 调用，即可按真实任务重建最小充分流程并输出通过 / 失败 / 未测试的校验结果。

## Architecture & Structure / 技术栈与目录结构

- **Stack**: Pure Markdown skill specification (`SKILL.md` YAML frontmatter + structured reference playbooks); zero runtime dependencies.<br>**技术栈**：纯 Markdown Skill 规范（`SKILL.md` YAML Frontmatter + 结构化参考手册），零运行时依赖。

```text
SKILL.md       Installable skill entry point, frontmatter metadata, non-negotiables, and workflow
references/    Playbooks: empty-drawer.md, principles.md, design-checks.md, review-template.md, verification.md, examples.md, skill-design-notes.md
README.md      Developer installation, structure, and maintenance guide
```

## Development & Testing / 开发与测试

| Command / 命令 | Description / 说明 |
| --- | --- |
| `npx skills add SonghaiFan/less-is-more --list` | Verify skill discovery and metadata via Skills CLI<br>通过 Skills CLI 校验 Skill 发现与元数据 |
| `npx skills update less-is-more` | Update a project-local installation<br>更新当前项目内已安装的 Skill |
| `npx skills update less-is-more --global` | Update a global installation<br>更新全局已安装的 Skill |

This repository has no build pipeline or automated test runner. After editing `SKILL.md` or `references/`, verify relative links, YAML frontmatter, and review output conformance against [references/verification.md](references/verification.md) and [references/review-template.md](references/review-template.md).

本仓库不含构建流程或自动化测试脚本。修改 `SKILL.md` 或 `references/` 后，请检查相对链接与 YAML Frontmatter，并对照 [references/verification.md](references/verification.md) 与 [references/review-template.md](references/review-template.md) 校验评审输出格式。

## Contributing / 参与贡献

1. Create a branch from `main`.<br>从 `main` 创建开发分支。
2. Keep `SKILL.md` and `references/` aligned (clearly separating observations, requirements, and hypotheses) and verify discovery via `npx skills add SonghaiFan/less-is-more --list`.<br>保持 `SKILL.md` 与 `references/` 一致（明确区分观察、要求与假设），并验证本地安装与发现正常。
3. Open a pull request explaining the revision and any sample review verification.<br>提交 Pull Request，说明修订原因及示例评审验证情况。

## License / 许可证

This is a private repository with no `LICENSE` file currently present.

本仓库为私有仓库，目前未包含 `LICENSE` 文件。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><picture data-monochrome="her-os"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.png" width="32" height="32" alt="her-os" title="her-os" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><picture data-monochrome="leftopen"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.png" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><picture data-monochrome="token-flow"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.png" width="32" height="32" alt="Token Flow" title="Token Flow" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><picture data-monochrome="aboard"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.png" width="32" height="32" alt="Aboard" title="Aboard" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><picture data-monochrome="roc"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.png" width="32" height="32" alt="ROC" title="ROC" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><picture data-monochrome="structured-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.png" width="32" height="32" alt="Structured Text" title="Structured Text" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><picture data-monochrome="tasty-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.png" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></picture></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
