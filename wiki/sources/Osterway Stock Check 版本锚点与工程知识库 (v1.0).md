---
title: Osterway Stock Check 版本锚点与工程知识库 (v1.0)
type: source
tags:
  - 工程实践
  - 全栈开发
  - 库存系统
  - Netlify
created: 2026-12-11
updated: 2026-12-11
sources:
  - "raw/Stock Check/docs/VERSION_ANCHOR_v1.0.md"
  - "raw/Stock Check/package.json"
---

# Osterway Stock Check 版本锚点与工程知识库 (v1.0)

> 原始资料：`raw/Stock Check/docs/VERSION_ANCHOR_v1.0.md`、`raw/Stock Check/package.json`（注：该目录当前已不在 `llm-wiki/raw/` 内，原工程位于工作区外部 `Osterway/Stock Check/`）

本文档是 [[entities/Osterway SDN BHD|Osterway SDN BHD]] 旗下库存操作工作台 [[entities/Osterway Stock Check|Osterway Stock Check]] 第一版生产可用基线（`v1.0-stable-anchor`）的工程知识库与恢复手册。

## 核心要点

1. **[[concepts/版本锚点 (Version Anchor)|版本锚点]]与部署坐标**
   - Git 标签 `v1.0-stable-anchor`（`main` 分支），对应 Netlify 站点 `osterway-stock-check`（`https://osterway-stock-check.netlify.app`）。
   - 已验证生产 Deploy ID：`6b1b03f7c43621c7fd5a63eb`（2026-12-11），已应用数据库迁移 `20261211000100_init_osterway_inventory`。

2. **业务规则与权限边界**
   - 100% 纯英文 UI，支持 3 个默认仓库（`WH-SP`、`WH-BP`、`WH-AJ`）。
   - 通过 `osterway_session`（`HttpOnly; SameSite=Lax; Max-Age=2592000`）实现 **30 天滑动续期免重登**。
   - **Boss / Staff 严格权限分离**：Staff 为只读，后端通过 `requireBoss` 对所有 `POST / PATCH / DELETE` 写接口及 `/api/users` 返回 `403 FORBIDDEN`；新注册用户默认 `pending`，需 Boss 审批激活。

3. **[[concepts/实时库存计算模型 (On-Hand vs Reserved vs Available)|实时库存计算模型]]**
   - 排除 `Draft` 与 `Cancelled` 流水。
   - `On-Hand = Σ Stock In − Σ Stock Out`，`Active Reserved = Σ Reserve`，`Available Remaining = On-Hand − Active Reserved`。

4. **4 大前端模块与防退化要求**
   - 按序排列：`InventoryCatalogModule`（默认分组全收起、12 列对齐、自研 `AutocompleteInput`）→ `WarehouseDistributionModule` → `BatchWatchlistModule` → `MovementLedgerEditorModule`（每页 30 行分页、Boss 专属 3-Step Guided Wizard）。
   - 375px 手机端零横向溢出。

5. **[[concepts/数据库迁移 Checksum 安全红线|数据库迁移安全红线]]**
   - 已应用的迁移文件严禁修改、重命名或删除，新增表或字段必须新建更大时间戳的增量迁移文件。
   - 回滚前后端代码不会覆盖线上 Postgres 真实库存数据。
