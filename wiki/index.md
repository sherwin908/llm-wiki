# 知识库总目录 (Index)

> 本文件由 AI 自动维护，记录 `wiki/` 中所有知识页面的分类索引与一句话摘要。
> 每次执行 **Ingest（摄入）**、**Query 归档** 或 **Lint（体检）** 后均应同步更新本页。

## 概览与综合 (Syntheses)

- [[syntheses/AI 编程 UI 交互动效设计指南（侧边栏・导航・转场・材质）|AI 编程 UI 交互动效设计指南（侧边栏・导航・转场・材质）]] — 综合 EP07/EP11/EP12/EP13 的 Web 与移动端交互选型矩阵与 AI 动效开发工作流。（2026-12-19）

## 核心概念与方法论 (Concepts)

- [[concepts/UI 交互动效提示词工程模式|UI 交互动效提示词工程模式]] — 通过上下文约束、运动学描述、显式反模式、边界要求与验收清单让 AI 产出高级交互动效。（2026-12-21）
- [[concepts/液态玻璃效果 (Liquid Glass)|液态玻璃效果 (Liquid Glass)]] — 基于动态背景折射采样、边缘高光厚度与交互形变融合的拟物理玻璃材质规范。（2026-12-11）
- [[concepts/连续性页面转场模式 (Shared Element & Container Transform)|连续性页面转场模式]] — 共享元素、容器变形、空间层级、手势驱动与遮罩揭幕五种转场模式及工程底线。（2026-12-11）
- [[concepts/版本锚点 (Version Anchor)|版本锚点 (Version Anchor)]] — 通过 Git Tag、线上坐标与防退化清单锁定生产基线并支持无损回滚的工程实践。（2026-12-11）
- [[concepts/实时库存计算模型 (On-Hand vs Reserved vs Available)|实时库存计算模型]] — 基于有效流水实时聚合 On-Hand、Active Reserved 与 Available Remaining 的计算公式与预留转出库流转。（2026-12-11）
- [[concepts/数据库迁移 Checksum 安全红线|数据库迁移 Checksum 安全红线]] — 已应用 SQL 迁移文件不可修改/重命名/删除、仅允许增量新文件及代码回滚不伤数据的生产规范。（2026-12-11）
- [[concepts/超级个体与AI变现路径|超级个体与AI变现路径]] — 「行业经验 + AI」核心竞争力公式、三大 AI 副业赛道与“作品集+接单渠道”商业闭环要点。（2026-12-21）
- [[concepts/不露脸画外音实拍口播 (Faceless B-roll Voiceover)|不露脸画外音实拍口播 (Faceless B-roll Voiceover)]] — 0 出镜商业短视频的 6 段转化漏斗、1.4s 快切节奏、B-roll 拍摄清单与四层音轨配方。（2026-12-19）
- [[concepts/极简杂志风短视频排版 (Editorial Minimalist Typography)|极简杂志风短视频排版 (Editorial Minimalist Typography)]] — 双字体混搭主标题、白底胶囊贴片、中轴字体变体高亮字幕与磨砂动态组件规范。（2026-12-19）
- [[concepts/文件驱动型 AI 工作流架构 (Skill + State + Log)|文件驱动型 AI 工作流架构 (Skill + State + Log)]] — 零代码纯文本 AI 流水线（1 份调度手册 + N 份岗位手册 + `state.json` + `run.log.jsonl`）与可验证完成标准设计。（2026-12-21）
- [[concepts/独立上下文审核机制 (Sub-agent Review)|独立上下文审核机制 (Sub-agent Review)]] — 通过隔离执行与审核上下文破解 AI「灯下黑」，配合结构化挑刺与 `attempts < 3` 熔断机制。（2026-12-21）

## 实体档案 (Entities)

- [[entities/阿帅实验室|阿帅实验室]] — 专注 UI 交互动效与 AI 编程提示词工程的内容创作者，代表作 EP07/EP11/EP12/EP13。（2026-12-11）
- [[entities/Osterway SDN BHD|Osterway SDN BHD]] — 主营地板与护墙板的企业实体，拥有 WH-SP、WH-BP、WH-AJ 三个默认仓库及 TikTok 内容推广渠道。（2026-12-19）
- [[entities/Osterway Stock Check|Osterway Stock Check]] — Osterway 的全栈库存操作工作台（React 19 + Vite 8 + Netlify Functions/Database），当前基线 v1.0-stable-anchor。（2026-12-11）
- [[entities/GenJi是真想教会你AI|GenJi是真想教会你AI]] — 深耕 AI 科普与教程的内容创作者（B站百大 UP 主），关注 AI 创作与变现落地。（2026-12-11）
- [[entities/empire.spc (Floor Wall Xpert By Mimie)|empire.spc (Floor Wall Xpert By Mimie)]] — 推广 Osterway SPC 地板的马来西亚 TikTok 账号，代表不露脸实拍口播 + 极简杂志风排版风格。（2026-12-19）

## 原始资料摘要 (Sources)

- [[sources/EP07 6种高级侧边栏交互 AI界面优化提示词|EP07 6种高级侧边栏交互 AI界面优化提示词]] — Web 管理后台 6 种侧边栏交互效果、视觉规范与验收清单。（2026-12-11）
- [[sources/EP11 液态玻璃卡片提示词|EP11 液态玻璃卡片提示词]] — 4 步渐进式液态玻璃组件提示词，含动态折射、边缘光影与降级要求。（2026-12-11）
- [[sources/EP12 五种高级底部导航提示词|EP12 五种高级底部导航提示词]] — 移动端 5 种高级底部导航交互模式提示词。（2026-12-11）
- [[sources/EP13 五种高级页面转场 AI 提示词|EP13 五种高级页面转场 AI 提示词]] — 移动端 5 种页面转场提示词与通用精修原则。（2026-12-11）
- [[sources/Osterway Stock Check 版本锚点与工程知识库 (v1.0)|Osterway Stock Check 版本锚点与工程知识库 (v1.0)]] — `raw/Stock Check/docs/VERSION_ANCHOR_v1.0.md` 与 `package.json` 的结构化摘要。（2026-12-11）
- [[sources/超级个体时代：不会AI变现？百大UP主教你用AI做副业|超级个体时代：不会AI变现？百大UP主教你用AI做副业]] — B站视频 `BV1tKwFzKEQe` 逐字稿摘要，拆解 AI 副业三大赛道、报班避坑与商业闭环。（2026-12-11）
- [[sources/TikTok 对标视频拆解：@empire.spc 不出镜纯口播 SPC 地板案例|TikTok 对标视频拆解：@empire.spc 不出镜纯口播 SPC 地板案例]] — 60s 不出镜 SPC 地板口播的实测参数、6 段分镜拆解与行业命名术语。（2026-12-19）
- [[sources/零基础搭建AI工作流-详细步骤|零基础搭建AI工作流-详细步骤]] — 零代码搭建纯文本 AI 工作流的 8 步实操指南、岗位手册模板、验收清单与三行业拆活示例。（2026-12-21）
