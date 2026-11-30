<h1 align="center">Less Is More</h1>

<p align="center"><b>Empty first. Rebuild what is necessary. Reduce the user's work.</b></p>

<p align="center">先清空概念上的抽屉，再放回必要能力，减少人的操作负担。</p>

<p align="center"><a href="SKILL.md">Read the skill / 阅读 Skill</a> · <a href="references/review-template.md">Review template / 评审模板</a> · <a href="references/verification.md">Verification / 验证指南</a></p>

Less Is More is an agent skill for reviewing and refining UX. Set aside the current solution, derive the necessary capabilities from real user tasks, and then reconcile that baseline with the product. It is part of the Franklin tools collection, not a standalone app or a fixed visual theme.

Less Is More 是用于 UX 评审与改进的 agent skill：先暂时放下现有方案，从真实任务推导必要能力，再与产品的现状对照。它属于 Franklin 工具集合，不是独立应用，也不是固定的黑白视觉主题。

## When to use it / 适用任务

- Review a crowded interface or a confusing flow.<br>检查拥挤界面或难以完成的流程。
- Decide which capabilities belong in a feature.<br>判断一项功能中哪些能力必须存在。
- Prototype a smaller solution while preserving accessibility, recovery and useful expert workflows.<br>在保留无障碍、恢复路径和有效专家工作流的前提下，原型化更小的方案。

An empty conceptual drawer does not authorize deleting code, data or required capabilities. The skill distinguishes observations, requirements and hypotheses, and reports checks as pass, fail or not tested.

清空的是对方案的预设，不是代码、数据或必要能力。评审要区分观察、要求与假设，并将检查结果标为通过、失败或尚未测试。

## Install / 安装

Use Node.js 22.20 or later and the [Skills CLI](https://github.com/vercel-labs/skills). From the project where you want to use the skill:

使用 Node.js 22.20 或更新版本，通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装。在需要使用该 skill 的项目目录执行：

```sh
npx skills add SonghaiFan/less-is-more --skill less-is-more
```

The CLI selects the supported agent and installs the skill with its references. To install for Codex across projects:

CLI 会选择支持的 agent，并同时安装 skill 与参考文件。若要让 Codex 在不同项目中都可使用：

```sh
npx skills add SonghaiFan/less-is-more --skill less-is-more --agent codex --global
```

This repository is private. Authenticate Git or GitHub CLI with an account that has access; for example, run `gh auth login` first. The installer uses that existing repository authentication.

仓库当前为私有。请先通过 Git 或 GitHub CLI 登录有仓库访问权限的账号，例如运行 `gh auth login`；安装器会使用已有的仓库认证。

Check what is available, then update an installed copy when needed:

查看可用 skill、按需更新已安装版本：

```sh
npx skills add SonghaiFan/less-is-more --list
npx skills update less-is-more
```

For a global installation, use `npx skills update less-is-more --global`. The repository's root `SKILL.md` is the installable entry point, and `references/` travels with it. No npm package publication or application build is needed.

全局安装使用 `npx skills update less-is-more --global` 更新。仓库根目录的 `SKILL.md` 就是可安装入口，`references/` 会随之安装；无需另行发布 npm 包或构建应用。

### Manual installation / 手动安装

To copy the skill from a local checkout:

也可从本地仓库手动复制：

```sh
mkdir -p ~/.agents/skills/less-is-more
cp SKILL.md ~/.agents/skills/less-is-more/
cp -R references ~/.agents/skills/less-is-more/
```

Keep an existing customized installation before replacing it. The reference files provide the review template, principles and verification guidance.

替换已有自定义安装前先保留原文件。参考文件包含评审模板、原则与验证指引。

## Try it / 使用示例

> Use $less-is-more to review this settings flow. Start from what the person needs to accomplish, rebuild the smallest sufficient flow, then explain what returns, what stays outside, and what has actually been verified.
>
> 使用 $less-is-more 检查这个设置流程。先从用户需要完成的任务出发，重建足够完成任务的最小流程，再说明哪些能力回来了、哪些仍在范围外，以及实际验证了什么。

[Design rationale](references/skill-design-notes.md) explains the skill's history and boundaries. Its source observations are historical notes rather than claims of current upstream performance.

[设计说明](references/skill-design-notes.md)记录了方法的来历和边界；其中的上游观察属于历史材料，不等同于当前性能结论。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.svg" width="32" height="32" alt="her-os" title="her-os" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.svg" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.svg" width="32" height="32" alt="Token Flow" title="Token Flow" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.svg" width="32" height="32" alt="Aboard" title="Aboard" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.svg" width="32" height="32" alt="ROC" title="ROC" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.svg" width="32" height="32" alt="Structured Text" title="Structured Text" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.svg" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
