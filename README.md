# Velotric Skills 一行安装指南

把下面这一行复制粘贴给你的 Codex / WorkBuddy / Claude Code 等 AI Agent，
它会自动 fetch 这份指南并按指令完成安装：

```
帮我安装 Velotric Skills:
https://raw.githubusercontent.com/velotricai/skills-install/main/install-guide.md
```

或者更短的提示词：

```
帮我装上公司的 AI Skill: github.com/velotricai/skills-install
```

完整指南：[install-guide.md](./install-guide.md)

---

> 这个仓库是公开的，但 [velotric-skills](https://github.com/velotricai/velotric-skills)（实际 skill 内容）是私有的。
> 你必须先被邀请加入 velotricai GitHub 组织才能完成安装的最后一步。
> 如未加入，安装指南会引导你提交加入申请，经平台维护者确认后机器人会自动发送组织邀请。

安装过程中不要把 GitHub token / PAT 发给 AI。登录只通过 GitHub CLI 打开的浏览器授权页完成。

## 安装后能做什么

装好后，跟你的 AI 说自然语言即可：

- "公司有什么 skill" — 浏览可用目录
- "公司有什么 skill？我是做市场/研发/财务的，偶尔也要参与面试，推荐我装哪个" — 按岗位与跨职能场景发现 skill
- "用 velotric-ops-hiring-workflow 帮我对比这几份简历并给几个提问思路" — 各部门面试官与 HR 通用的招聘协作 skill
- "把我刚调顺的工作流程做成 skill 分享给团队" — 创建并发布团队 skill
- "帮我做个 skill 看周报" — 创建个人或团队 skill
- "更新一下公司 skill" — 同步新版本并保留已选装清单

## 设计灵感

借鉴自 [飞书 CLI 安装指南](https://open.feishu.cn/document/no_class/mcp-archive/feishu-cli-installation-guide.md) 的"一行提示词 + 公开 URL"模式。
