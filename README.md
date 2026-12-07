# 执行档案

按业务划分的执行情况记录（脱敏公开版——产品/技术事实；人事/客户/治理细节保留在私有仓库）。

## 三级 OKR 结构

本仓库按三级记录目标：**下一级是对上一级的意义细分，不是直接引用**。

- **公司级**：`quanttide-tech/index.md` 记量潮科技的公司目标，来自各业务目标的汇总——每个业务一条关键结果，写该业务要做到什么。
- **业务级**：`<业务>/index.md`（如 `quanttide-tech/qtclass/index.md`）记该业务的总体 OKR——一句话目标 + 若干可验收的关键结果，不写活动、不写任务清单。
- **职能级**：业务目录下的职能档案（`learn.md`、`product.md`、`business.md` 等）各记一组职能 OKR——把业务级 OKR 在本职能上**细分**成一组具体的目标与关键结果，用本职能的语言重写它意味着什么；不写「见 index.md 的某条」这类引用。职能档案以下依次是「事项（按优先级排序）」与「现状与背景」。

三条附带规定：同一件事不在两级重复同一句话，上一级写方向与结果、下一级写它在本职能里具体意味着什么；汇总方向是单向的，公司级由业务级汇总、业务级由职能级支撑；改了任一级都要回看上一级措辞是否还站得住。

## 目录结构

- `quanttide-tech/` — 量潮科技的执行档案，按 **业务 × 职能** 组织：
  - [量潮数据](quanttide-tech/qtdata/index.md)：商务（business.md）、产研（product.md）
  - [量潮课堂](quanttide-tech/qtclass/index.md)：学习（learn.md）、产研（product.md）
  - [量潮云](quanttide-tech/qtcloud/index.md)：媒体云（qtcloud-media.md）、执行云（qtcloud-execute.md）、人事云（qtcloud-human.md）、沟通云（qtcloud-connect.md）、元工程第二大脑（qtcloud-meta.md）
- `quanttide-alliance/` — 量潮联盟的执行档案：`qtrecurit/`、`qtcrowd/`，[组级 index](quanttide-alliance/index.md)。
- [quanttide-founder/](quanttide-founder/index.md) — 创始人的目标与关键结果。
- [quanttide-institute/](quanttide-institute/index.md) — 量潮研究院的目标与关键结果。
- [quanttide-academy/](quanttide-academy/index.md) — 量潮实训基地的目标与关键结果。
- `README.md` — 仓库入口；`AGENTS.md` — 目录与维护约定。

## 详见

目录职责与维护约定见 [AGENTS.md](AGENTS.md)。
