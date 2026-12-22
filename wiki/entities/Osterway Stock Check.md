---
title: Osterway Stock Check
type: entity
tags:
  - 软件项目
  - React
  - Netlify
  - 全栈开发
created: 2026-12-11
updated: 2026-12-11
sources:
  - "[[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)]]"
---

# Osterway Stock Check

为 [[entities/Osterway SDN BHD|Osterway SDN BHD]] 打造的库存操作工作台（Stock Operations Workbench），目前以 [[concepts/版本锚点 (Version Anchor)|版本锚点]] `v1.0-stable-anchor` 作为生产基线。

## 技术栈与架构

- **前端**：React 19.3 + Vite 8.4 + TypeScript 5.9 + Tailwind CSS v4 + `@phosphor-icons/react`
- **后端**：Netlify Functions（`netlify/functions/*.mts`，使用 scrypt 密码哈希与 30 天滑动会话 Cookie）
- **数据库**：Netlify Database（Postgres），迁移目录位于 `netlify/database/migrations/`，核心表包括 `users`、`sessions`、`warehouses`、`products`、`stock_movements`
- **构建配置**：`vite.config.ts` 中显式关闭 Edge Functions（`edgeFunctions: { enabled: false }`）以规避本地 Deno `--allow-scripts` 冲突

## 生产环境坐标

- **线上地址**：https://osterway-stock-check.netlify.app
- **Netlify 站点**：`osterway-stock-check`（Site ID: `f6d4d409-0ea3-402a-b321-015e28e3162e`）
- **基线标签**：`v1.0-stable-anchor`（`main` 分支）

## 核心业务模块

1. **Inventory Catalog** (`InventoryCatalogModule.tsx`)：按产品分组展示库存，默认收起，支持按仓库与 Color-Lot 批次展开。
2. **Warehouse Stock Distribution** (`WarehouseDistributionModule.tsx`)：分仓库可用/预留统计与品类占比，支持点击联动全局过滤。
3. **Batch & Reservation Watchlist** (`BatchWatchlistModule.tsx`)：进行中预留与低库存警戒、Color-Lot 批次追踪；支持一键 `Dispatch` 将预留转为出库。
4. **Stock Movement Ledger & Guided Editor** (`MovementLedgerEditorModule.tsx`)：每页 30 行流水账本，Boss 专属三步向导编辑器。

## 相关概念

- [[concepts/实时库存计算模型 (On-Hand vs Reserved vs Available)|实时库存计算模型]]
- [[concepts/版本锚点 (Version Anchor)|版本锚点 (Version Anchor)]]
- [[concepts/数据库迁移 Checksum 安全红线|数据库迁移 Checksum 安全红线]]
