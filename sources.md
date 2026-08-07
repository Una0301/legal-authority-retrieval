# 权威来源清单与集成要点

本文件为 `legal-authority-retrieval` skill 的参考明细，列出各来源分组的入口、清华法律 skill 清单、北大法宝 MCP 使用要点。检索时按分组构造查询，每组取 Top 3–5 篇。

---

## A. 红圈所官网（8 家）

优先检索各所「专业文章 / 实务研究 / 资讯」栏目，关注其针对具体法律问题的实务解读。

| 律所 | 官网域名 | 检索建议 |
|------|----------|----------|
| 君合 | junhe.com | `site:junhe.com <关键词> 实务` |
| 方达 | fangdalaw.com | `site:fangdalaw.com <关键词>` |
| 金杜 | kwm.com | `site:kwm.com <关键词> 实务` |
| 中伦 | zhonglun.com | `site:zhonglun.com <关键词>` |
| 海问 | haiwen.com.cn | `site:haiwen.com.cn <关键词>` |
| 环球 | globallawoffice.com | `site:globallawoffice.com <关键词>` |
| 通商 | commerceandfinance.com | `site:commerceandfinance.com <关键词>` |
| 竞天公诚 | jingtian.com | `site:jingtian.com <关键词>` |

> 若某所官网检索结果少，可改用「`<律所名> <关键词> 文章`」广域检索。

---

## B. 司法机关 / 监管机关官网

| 机关 | 官网域名 | 重点栏目 |
|------|----------|----------|
| 最高人民法院 | court.gov.cn | 权威发布、司法解释、典型案例、公报 |
| 最高人民检察院 | spp.gov.cn | 权威发布、指导性案例、司法解释 |
| 司法部 | moj.gov.cn | 法律法规、部门规章 |
| 中国证监会 | csrc.gov.cn | 行政处罚、监管规则、问答 |

> 官网信息为最高采信层级，与北大法宝口径冲突时以官方最新发布为准。

---

## C. 法院公报 / 官方微信公众号

- 各级法院**公报**与**官网**发布的案例与解读（如 `shcourt.gov.cn` 上海法院网、`sdcourt.gov.cn` 山东法院网等）。
- 法院**官方微信公众号**文章：调用 `wechat-article-search` skill 检索（如已安装），示例账号：最高人民法院、各地高院/中院官微。
- 技巧：公众号文章优先取官方认证账号，注明「公众号：XXX」与发布时间。

---

## D. 用户指定站点

| 站点 | 入口 / 说明 |
|------|-------------|
| 上海二中院 | 上海法院网 shcourt.gov.cn（检索「上海二中院」） |
| 山东高院 | 山东法院网 sdcourt.gov.cn |
| 上海一中院 | 上海法院网 shcourt.gov.cn（检索「上海一中院」） |
| 中国民商法律网 | civillaw.com.cn（中国人民大学民商事法律科学研究中心） |
| 法学学术前沿 | 微信公众号「法学学术前沿」+ 中国法学网 iolaw.org.cn |
| 天同诉讼 | 天同律师事务所 tiantonglaw.com / 微信公众号「天同诉讼圈」 |

---

## E. 专业法律平台

| 平台 | 入口 | 说明 |
|------|------|------|
| 威科先行 | wkinfo.com.cn | 需账号；如未接入 MCP 则注明「未能检索」 |
| 无讼 | wusong.com | 案例与实务文章 |

> 未接入或需登录的平台，明确标注不可用，不臆造内容。

---

## 清华 38 法律 skill（协同调用）

按任务类型选用，示例（名称见 `~/.workbuddy/skills/` 下 Legal-* 系列）：

- 事实/要素：`legal-element-extraction`、`dispute-issue-identification`
- 规范检索与效力：`legal-article-retrieval`、`legal-norm-validity-check`、`other-legal-retrieval`
- 推理与论证：`deductive-reasoning`、`inductive-reasoning`、`analogical-reasoning`、`teleological-interpretation`、`systematic-interpretation`、`argument-chain-construction`、`argument-strength-evaluation`
- 案例：`case-retrieval`、`evidence-evaluation`、`evidence-argument-chain`
- 文书与结论：`legal-document-formatting`、`legal-document-summarization`、`formal-legal-consequence`、`legal-judgment-prediction`

> 在 Phase 1 完成基础分析，Phase 2 再用本 skill 补强权威来源。

---

## 北大法宝 MCP（pkulaw，已连接）

- 用途：检索现行**法条、司法解释、典型案例、类案裁判规则**。
- 在 Phase 1 调用，作为基础分析的权威依据之一。
- 与官网最新发布冲突时，以官方口径为准，北大法宝作补充。

---

## 检索与采信通则

1. 每组来源 Top 3–5 篇，记录：标题 / 来源 / 时间 / 链接 / 核心观点。
2. 来源层级：`官方/司法机关 ＞ 北大法宝 ＞ 红圈所/专业平台 ＞ 学术`。
3. 冲突以官方与北大法宝为准，红圈所/学术作参考延展。
4. 无法访问或检索无果，明确标注，不编造。
