---
title: 版本锚点 (Version Anchor)
type: concept
tags:
  - 工程实践
  - Git
  - AI协作
created: 2026-12-11
updated: 2026-12-11
sources:
  - "[[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)]]"
---

# 版本锚点 (Version Anchor)

**版本锚点**是一种在 AI 辅助迭代开发中防止“改出问题或 UI 退化”的工程实践：在某个版本经过完整验证并成功上线后，通过 **Git Tag + 结构化锚点文档** 将其锁定为稳定基线。

## 核心构成

1. **唯一 Git 标签**：如 `v1.0-stable-anchor`，提供秒级代码回滚坐标。
2. **线上部署与数据库坐标**：记录对应的 Deploy ID、Site ID 与已执行的数据库迁移版本，确保代码回滚时清楚云端状态。
3. **防退化清单（Do Not Regress）**：明确记录已验收的权限边界、计算公式与细致 UI 交互规则（如响应式断点、默认收起状态、自研组件替代原生控件的约束），作为后续 AI 改代码的硬性约束。
4. **分级回滚手册**：
   - 单文件恢复：`git checkout <tag> -- <file>`
   - 放弃未提交改动：`git reset --hard <tag> && git clean -fd`
   - 已提交错误代码的备份回退：先建 `backup-before-rollback` 分支再 `reset --hard <tag>`

## 应用实例

- [[entities/Osterway Stock Check|Osterway Stock Check]] 的 `v1.0-stable-anchor`（详见 [[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)|原始文档摘要]]）。
