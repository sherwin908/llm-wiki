---
title: 数据库迁移 Checksum 安全红线
type: concept
tags:
  - 数据库
  - Netlify
  - 工程实践
created: 2026-12-11
updated: 2026-12-11
sources:
  - "[[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)]]"
---

# 数据库迁移 Checksum 安全红线

在使用托管迁移工具（如 Netlify Database / Postgres migrations）的生产项目中，已应用的迁移脚本受到校验和（Checksum）保护，必须严格遵守以下安全边界：

1. **禁止修改历史迁移文件**：严禁修改、重命名或删除任何已在生产环境执行过的迁移 SQL 文件，否则后续部署会因 Checksum 不匹配而直接失败。
2. **只做增量迁移**：任何新增表、字段或索引的需求，都必须新建一个时间戳更晚的迁移文件来执行增量变更。
3. **代码回滚与数据隔离**：回滚前端或后端代码并重新部署，只会恢复应用逻辑，**不会覆盖或清空线上数据库中的真实业务数据**。

## 应用实例

- [[entities/Osterway Stock Check|Osterway Stock Check]] 中已锁定 `20261211000100_init_osterway_inventory.sql`。
