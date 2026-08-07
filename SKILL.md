---
name: legal-authority-retrieval
agent_created: true
description: "This skill should be used when performing any Chinese legal analysis, legal research, case study, legal-opinion drafting, statute or case retrieval, or legal writing. It mandates an authority-source retrieval step searching red-circle law firm official websites (君合/方达/金杜/中伦/海问/环球/通商/竞天公诚), the Supreme People's Court and other judicial/regulatory official sites, authoritative legal platforms, and user-specified court/academic sites, then aggregates these professional sources with the Peking University Law (北大法宝) MCP and Tsinghua's 38 legal skills to produce more reliable, well-sourced output."
---

# Legal Authority Retrieval（法律分析权威来源检索）

## Overview

在法律分析任务中，于「基础分析」之外强制增加一步「权威来源检索」：实时检索红圈所官网、最高人民法院及其他司法/监管机关官网、权威法律平台、用户指定的法院与学术站点上的专业文章与信息，并将这些来源与北大法宝 MCP、清华大学 38 个法律 skill 的结果汇总，使最终输出更专业、更可靠、可被溯源。

该 skill 为**流程型（workflow）**技能，与既有法律能力协同工作，本身不替代法律推理，而是为其补强「行业实务 + 官方口径 + 学术观点」的权威支撑。

## When to Use（触发条件）

满足以下任一情形即自动启用，且在法律分析流程中**不可跳过**检索步骤：

- 进行法律分析、法律检索、类案检索、法条检索、争议焦点梳理
- 起草法律意见书、代理词、答辩状、备忘录等法律文书
- 回答具体法律问题并需给出可靠结论与依据
- 用户明确要求「权威」「深度」「严谨」「可溯源」的法律分析

## Workflow

### Phase 0 — 触发与协同

任务一开始即激活本 skill，并协同调用（而非取代）相关既有能力：

- **清华 38 法律 skill**：按任务类型选用，例如 `legal-element-extraction`（要素提取）、`legal-norm-validity-check`（法条效力校验）、`case-retrieval`（类案检索）、`deductive-reasoning`（演绎推理）、`argument-chain-construction`（论证链）等。
- **北大法宝 MCP（pkulaw connector）**：检索现行法条、司法解释、典型案例、类案裁判规则。

先完成基础分析草稿，再进行权威来源检索做补充印证。

### Phase 1 — 基础分析（北大法宝 MCP + 清华法律 skill）

1. 依据任务调用合适的清华法律 skill 完成事实/要素提取、规范匹配与推理。
2. 使用北大法宝 MCP 检索法条、案例、类案与裁判规则。
3. 产出**基础分析草稿**（结论 + 初步依据）。

### Phase 2 — 权威来源检索（本 skill 核心）

针对具体法律问题，构造定向查询，按 `references/sources.md` 中的来源分组，使用 WebSearch / WebFetch 检索：

- **A. 红圈所官网（8 家）**：君合、方达、金杜、中伦、海问、环球、通商、竞天公诚
- **B. 司法机关官网**：最高人民法院、最高人民检察院、司法部、中国证监会
- **C. 法院公报 / 官微**：各级法院公报与官方微信公众号（公众号文章可用 `wechat-article-search` skill 检索）
- **D. 用户指定站点**：上海二中院、山东高院、上海一中院、中国民商法律网、法学学术前沿、天同诉讼
- **E. 专业法律平台**：威科先行、无讼等（已接入则调用，未接入则注明）

**检索要求**

- 每组来源取最相关的 **Top 3–5 篇**文章，平衡时效与成本。
- 每条记录：**标题、来源、发布时间（如可得）、链接、核心观点摘要**。
- 同城多源时优先官方与最新内容，去重。

**检索技巧**

- 善用 `site:` 限定，例如 `site:kwm.com <法律问题关键词> 实务` 或 `<律所名> <关键词> 文章`。
- 官网优先查「权威发布 / 司法解释 / 典型案例 / 公报」栏目。
- 公众号文章调用 `wechat-article-search` skill（如已安装）。
- 摘要不足时用 WebFetch 抓取正文提取要点；无法访问的链接注明「未能抓取」，**不得编造内容**。

### Phase 3 — 汇总与采信

1. 将权威来源发现与 Phase 1 基础分析合并。
2. **冲突处理**：以**官方文件与北大法宝口径为准**；红圈所评论、学者观点作为补充参考。明确标注来源层级：
   `官方/司法机关 ＞ 北大法宝 ＞ 红圈所/专业平台 ＞ 学术`
3. 去重并保留最权威、最新条目，标注检索日期。
4. 某来源分组无结果时，明确说明「未检得」，不臆造。

### Phase 4 — 输出（内嵌章节）

法律分析结论之外，内嵌「权威来源检索」章节，列出关键文章与要点并附来源链接，说明其如何印证或延展基础分析。章节模板见下文。

## 输出模板：权威来源检索章节

```markdown
## 权威来源检索
（检索日期：YYYY-MM-DD）

### 一、红圈所实务观点
- [金杜] 《文章标题》— 核心观点…（链接）
- [中伦] 《文章标题》— 核心观点…（链接）

### 二、司法机关官方口径
- [最高人民法院] 《…》— 要点…（链接）
- [证监会] 《…》— 要点…（链接）

### 三、法院公报 / 官微与指定站点
- [上海一中院] …（链接）
- [中国民商法律网] …（链接）
- [天同诉讼] …（链接）

### 四、专业平台
- [威科先行] …（如已接入）

### 采信说明
- 与北大法宝/官方口径一致处：…
- 红圈所/学术补充观点：…
- 来源层级标注：官方/司法机关 ＞ 北大法宝 ＞ 红圈所/专业平台 ＞ 学术
```

## Guardrails（约束）

- 始终以官方与北大法宝口径为最终依据，红圈所与学术观点仅作参考与延展。
- 所有引用必须可溯源（标题 + 链接 + 来源）；无法核验的内容不得写入结论。
- 不编造文章、链接或数据；检索失败明确标注。
- 本 skill 为补强流程，不替代法律专业判断与既有法律 skill 的推理。

## Resources

- `references/sources.md` — 各来源分组的域名 / 栏目入口、清华法律 skill 清单、北大法宝 MCP 使用要点。
