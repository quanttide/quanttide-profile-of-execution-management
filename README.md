# 执行档案

量潮科技的执行档案仓（quanttide-profile-of-execution-management）：按 **业务 × 职能** 记录公司、各业务与各职能的目标（OKR）和执行现状。脱敏公开版——只含产品/技术事实，人事、客户与治理细节留在私有仓库。

## 基本功能

1. **记目标**——按公司、业务、职能三级记录 OKR，下一级是对上一级的意义细分，不是引用（见下方「三级 OKR 结构」）。
2. **记进展**——职能档案里的「事项（按优先级排序）」与「现状与背景」，回答这条线发生过什么、现在到哪、哪些已暂缓。
3. **供对齐**——对上汇报与内部对齐的目标口径以本仓为准；同一件事不在两级重复同一句话。

## 三级 OKR 结构

- **公司级**：`quanttide-tech/index.md` 记量潮科技的公司目标，来自各业务目标的汇总——每个业务一条关键结果，写该业务要做到什么。
- **业务级**：`<业务>/index.md`（如 `quanttide-tech/qtclass/index.md`）记该业务的总体 OKR——一句话目标 + 若干可验收的关键结果，不写活动、不写任务清单。
- **职能级**：业务目录下的职能档案（`learn.md`、`product.md`、`business.md` 等）各记一组职能 OKR——把业务级 OKR 在本职能上**细分**成一组具体的目标与关键结果，用本职能的语言重写它意味着什么，不写「见 index.md 的某条」这类引用。职能档案以下依次是「事项（按优先级排序）」与「现状与背景」。

汇总方向是单向的：公司级由业务级汇总，业务级由职能级支撑；改了任一级都要回看上一级措辞是否还站得住。

## 结构

```
quanttide-tech/                 量潮科技（公司级 index 在此）
  index.md                      公司级目标 ← 各业务汇总
  qtdata/   index.md + business.md + product.md
  qtclass/  index.md + learn.md + product.md
  qtcloud/  index.md + qtcloud-media/execute/human/connect/meta.md
quanttide-alliance/             量潮联盟：index.md + qtrecurit/ + qtcrowd/
quanttide-founder/              创始人：index.md
quanttide-institute/            量潮研究院：index.md
quanttide-academy/              量潮实训基地：index.md
quanttide-class/                量潮课堂：index.md + 各班级目录（vibe-coding/vibe-creating/vibe-writing/vibe-working/production-internship）
README.md                       仓库入口（本文件）
AGENTS.md                       目录与维护约定
```

入口：[量潮科技](quanttide-tech/index.md)——[量潮数据](quanttide-tech/qtdata/index.md) · [量潮课堂](quanttide-tech/qtclass/index.md) · [量潮云](quanttide-tech/qtcloud/index.md)；[量潮联盟](quanttide-alliance/index.md) · [创始人](quanttide-founder/index.md) · [量潮研究院](quanttide-institute/index.md) · [量潮实训基地](quanttide-academy/index.md) · [量潮课堂](quanttide-class/index.md)——[AI 创意班](quanttide-class/vibe-creating/index.md) · [AI 编程班](quanttide-class/vibe-coding/index.md) · [AI 写作班](quanttide-class/vibe-writing/index.md) · [AI 办公班](quanttide-class/vibe-working/index.md) · [生产实习班](quanttide-class/production-internship/index.md)。

各文件职责：

- `index.md`（每级各一份）——该级的目标与关键结果；不写目录/索引，索引归本 README。
- `<职能>.md`（业务目录内）——职能级 OKR + 事项（按优先级排序）+ 现状与背景；产品侧另有「已暂缓」，列出明确不做的事与暂缓理由。

事项的四级优先级：**紧急/P0**（外部日程已到点或逾期即损失）、**高/P1**（不定就反复返工，或已写进关键结果）、**中/P2**（影响体验效率但不卡主线）、**低/P3**（依赖他人或纯支撑）。

## 维护约定

见 [AGENTS.md](AGENTS.md)。要点：目标口径按本文件的「三级 OKR 结构」；新增或改名文件要连带改本 README 的目录与 AGENTS 的目录注释；变更在 `data/profile` 子模块内提交，父仓库随后更新子模块指针。
