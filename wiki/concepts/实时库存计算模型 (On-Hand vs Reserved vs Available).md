---
title: 实时库存计算模型 (On-Hand vs Reserved vs Available)
type: concept
tags:
  - 业务建模
  - 库存管理
created: 2026-12-11
updated: 2026-12-11
sources:
  - "[[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)]]"
---

# 实时库存计算模型 (On-Hand vs Reserved vs Available)

在面向多仓库与客户预留（Reservation）的库存系统中，将所有库存变动记录为统一流水（Ledger），通过聚合有效流水实时计算三个核心指标。

## 有效流水范围

- 仅统计已生效的流水，**排除 `Draft`（草稿）与 `Cancelled`（已取消）** 状态的记录。

## 计算公式

1. **On-Hand（在库实物量）**
   $$\text{On-Hand} = \sum \text{Stock In} - \sum \text{Stock Out}$$
2. **Active Reserved（有效预留量）**
   $$\text{Active Reserved} = \sum \text{Reserve}$$
   仅统计 `Confirmed` 与 `Reserved` 状态的记录。
3. **Available Remaining（可用余量，主显指标）**
   $$\text{Available Remaining} = \text{On-Hand} - \text{Active Reserved}$$

## 预留转出库的状态流转

当预留订单实际发货（例如在 [[entities/Osterway Stock Check|Osterway Stock Check]] 的 Watchlist 中点击一键 `Dispatch`）时，系统将对应流水的 `reserve_qty` 转为 `stock_out_qty` 并把 `reserve_qty` 清零，从而在保持 `Available Remaining` 守恒的同时扣减 `On-Hand` 与 `Active Reserved`。
