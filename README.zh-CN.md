# Less Is More

**先清空概念上的抽屉，再放回必要能力，减少人的操作负担。**

[阅读 Skill](SKILL.md) · [评审模板](references/review-template.md) · [验证指南](references/verification.md) · [English](README.md)

Less Is More 是用于 UX 评审与改进的 agent skill：先暂时放下现有方案，从真实任务推导必要能力，再与产品的现状对照。它属于 Franklin 工具集合，不是独立应用，也不是固定的黑白视觉主题。

## 适用任务

- 检查拥挤界面或难以完成的流程。
- 判断一项功能中哪些能力必须存在。
- 在保留无障碍、恢复路径和有效专家工作流的前提下，原型化更小的方案。

清空的是对方案的预设，不是代码、数据或必要能力。评审要区分观察、要求与假设，并将检查结果标为通过、失败或尚未测试。

## 安装

将整个文件夹复制到 agent 支持的 skill 目录。对于本地 Agent Skills 配置，在本仓库目录执行：

```sh
mkdir -p ~/.agents/skills/less-is-more
cp SKILL.md ~/.agents/skills/less-is-more/
cp -R references ~/.agents/skills/less-is-more/
```

替换已有自定义安装前先保留原文件。入口是 `SKILL.md`，`references/` 包含模板、原则与验证指引；没有应用运行时或构建步骤。

## 使用示例

> 使用 $less-is-more 检查这个设置流程。先从用户需要完成的任务出发，重建足够完成任务的最小流程，再说明哪些能力回来了、哪些仍在范围外，以及实际验证了什么。

[设计说明](references/skill-design-notes.md)记录了方法的来历和边界；其中的上游观察属于历史材料，不等同于当前性能结论。
