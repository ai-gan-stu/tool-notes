---
name: Tavily
type: websites
aliases: ["tavily.com", "Tavily API", "Tavily Search API", "Tavily MCP"]
homepage: https://www.tavily.com/
repo: ""
status: active
pricing: freemium
tested: false
verified: 2026-12-26
tags: ["AI 搜索 API", "联网搜索", "网页抽取", "Agent 工具", "MCP"]
related: []
---

# Tavily

> 一句话定位：给 AI Agent 用的"联网层" API，一个 key 覆盖网页搜索、正文抽取、站点爬取和研究报告，按 credits 计费。

## 它是什么

- 形态：面向开发者的 Web 访问 API（SaaS），不是给普通用户用的搜索网页；提供 REST API、Python / JavaScript SDK 和托管 MCP。
- 官方定位："One secure API for real-time web access." 目标用户是构建 Agent、RAG 和 LLM 应用的人。
- 五个能力端点：`/search`（实时搜索，返回标题、URL、相关性分数和片段，可选生成短答案）、`/extract`（从指定 URL 抽正文）、`/map`（生成站点 URL 结构图）、`/crawl`（从起点爬站并抽取）、`/research`（多轮搜索生成带引用的研究报告）。
- 公司变动：2026-02-10 官方公告 Tavily 加入 Nebius（AI 基础设施公司）；公告称 API、数据政策和"零数据保留"原则不变。
- 官方自报规模：300 万+ 开发者、3.5 亿+ 月请求、99.99% 可用性、`/search` p50 延迟 180 ms（均为厂商口径，实测见"局限与坑"）。
- MCP：官方托管服务器 `https://mcp.tavily.com/mcp`，提供 search / extract / map / crawl 工具，支持 API key 或 OAuth；开源仓库 `tavily-ai/tavily-mcp`（MIT）。

## 适用场景

- 给 Agent / RAG / 聊天机器人加实时网页信息 → 调 `/search`，直接拿到清洗后的片段和相关性分数，省掉自己拼 SERP + 爬虫 + 正文清洗。
- 手里已有一批 URL，只要正文 → `/extract`，失败不计费。
- 摸清一个网站有哪些页面 → `/map`；整站抓取整理成知识库 → `/crawl`。
- 让 Claude、Cursor 等客户端联网 → 接官方 Tavily MCP，调用消耗同一个账号的 credits。
- 生成带引用的调研初稿 → `/research`（每次动态扣 4–250 credits，比普通搜索贵，先算额度）。
- 技术栈已用 LangChain / LlamaIndex / CrewAI 等 → 文档和社区集成多，接入路径短。
- **不适用**：
  - 想要开箱即用的搜索网站或聊天产品 → Tavily 是 API，不是消费级搜索站。
  - 做 Google 排名监控、SEO 位次追踪 → 它不返回原始 SERP 位次，用 SerpAPI / Serper 一类更合适。
  - 需要城市级地域定向（只支持国家级），或要求结果默认带发布日期（默认不带）。
  - 完全零成本跑大量查询 → 免费 1,000 credits/月、100 RPM，很快会撞限。

## 核心能力

- 搜索：多档 `search_depth`（basic / advanced 等，深度影响扣费）、主题（general / news）、时间范围、域名包含 / 排除、国家加权、`include_answer`、`include_raw_content`。
- 抽取：批量 URL，basic / advanced 两档深度，输出可直接喂给模型的正文。
- 站点：`/map` 出 URL 地图，`/crawl` 按 `instructions` 选择性抓取。
- 研究：`/research` 输出带引用的报告，有 mini / pro 两档模型，按次动态扣 credits。
- 安全与合规（官网口径）：检索层拦截 PII 泄漏、prompt injection 和恶意来源；零数据保留。
- 接入：REST API、Python / JS SDK、托管 MCP（API key / OAuth）、在线 Playground。

## 上手与成本

- 免费 Researcher 档：1,000 credits / 月，无需信用卡，100 RPM；额度每月 1 日重置；用完即停，等重置或升级。
- Pay as you go：$0.008 / credit，额度耗尽后可按量继续跑。
- 月付套餐（官方文档，2026-12-26 查）：Project 4,000 credits / $30；Bootstrap 15,000 / $100；Startup 38,000 / $220；Growth 100,000 / $500；Enterprise 定制。
- 扣费规则（官方文档，2026-12-26 查）：
  - Search：basic 1 credit / 次，advanced 2 credits / 次。
  - Extract：每 5 个成功 URL 扣 1 credit（basic）/ 2 credits（advanced）；失败不扣。
  - Map：每 10 页 1 credit；带 `instructions` 每 10 页 2 credits。
  - Crawl = Map + Extract（例：basic 抓 10 页 = 1 + 2 = 3 credits）。
  - Research：每次最少 4 credits（mini）/ 15 credits（pro），最多 110 / 250 credits。
- 换算：免费额度约等于 1,000 次基础搜索；PAYG 下约 $8 / 1,000 次基础搜索。
- 速率限制按组织或账号共享：免费 100 RPM；开通 PAYG 或 Project / Bootstrap / Startup 1,000 RPM；Growth / Scale 1,500 RPM；`/crawl`、`/map` 所有档上限 100 RPM，`/research` 20 RPM。超限返回 429（带 `Retry-After`）；免费档带 `max_age_hours` 时可能遇到 434（flex 层满）。
- 上手难度：**中低**。调 API 或接 MCP 只要几分钟；要让结果质量稳定（搜索深度、过滤、提示词）需要试几轮。

## 优点

- 一个 key 覆盖搜索、抽取、爬站、研究，返回结果已为 LLM 整理好（标题、URL、相关性分数、正文片段），省掉整条预处理管线。
- 生态集成广：LangChain、LlamaIndex、CrewAI 等框架有现成接入，官方提供 Python / JS SDK 和 MCP。
- 按请求固定扣 credits，长 PDF、长网页不按页加价，批量抽取长文档时成本可预测。
- 免费档友好：1,000 credits / 月且不用绑卡，个人验证想法够用。
- MCP 接入顺：托管服务器加 OAuth，在 Claude / Cursor 里挂上就能联网，不必自己写脚本。

## 局限与坑

- 质量不是公认第一，基准互相打架：AIMultiple 2026 Agentic Search 基准（120 道英文题、每配置单次测试）里 Tavily basic / advanced 答案准确率约 58%，低于 Parallel Advanced（约 87%）和 Exa Fast（约 83%）；Marquee Data 2026-12-12 的 200 次搜索实测中它最快（中位 0.84 秒）、首条含答案率 97% 排第二，但官网标称的 180 ms 中位延迟没有复现。最好拿自己的真实查询抽样测。
- 技术、小众和精确短语类查询偏弱：社区反馈这类问题结果泛；默认结果不带发布日期，地域只到国家级。
- 单价不算便宜：PAYG 约 $8 / 1,000 次基础搜索，高于 Brave Search API 的约 $5 档；社区有用户因成本转去 Exa 的讨论。
- 限额按组织共享：测试和生产共用一个 429 额度；免费档 100 RPM，带 `max_age_hours` 时会走 flex 层，高峰期可能 434；额度用尽且未开 PAYG 会直接停止服务。
- 检索链透明度有限：公开资料中未见关于自有索引规模的明确说明，对合规敏感的团队是长期依赖风险。
- 社区口碑中等偏上：superintelligence-plugins 汇总 194 条 Reddit / Hacker News 一手发言（截至 2026-12-15），加权 73% 好评，主要抱怨集中在可靠性与速度。
- 公司变动：2026-02 并入 Nebius，官方承诺 API 和数据政策不变，但后续定价与路线值得留意。
- 中文体验：官网、控制台和文档都是英文；国内网络访问 `api.tavily.com` 的稳定性未核实，需要自测。

## 相似产品对比

| 产品 | 与本工具的关键差异 | 什么情况下选它 |
| --- | --- | --- |
| [Exa](https://exa.ai) | AI 原生语义检索索引，擅长找相似内容和实体发现，也提供正文抽取；不是传统关键词搜索 | 需要语义发现、相似文档 / 公司 / 人物列表，或更看重检索质量与索引透明度 |
| [Firecrawl](https://www.firecrawl.dev) | 以爬取为核心（scrape / crawl / map / extract / search），按返回页面数计费，有开源版可自托管 | 主要任务是整站抓取、JS 较重的站点，或想自己部署爬虫 |
| [Brave Search API](https://brave.com/search/api/) | 有独立网页索引，按请求计费更便宜，返回偏原始结果，需要自己清洗抽取 | 查询量大、对成本敏感，团队有能力自行处理结果 |
| [Perplexity Sonar（API）](https://docs.perplexity.ai/) | 搜索和模型推理合成一次调用，直接产出带引用的成稿答案 | 要直接给用户看"带引用的回答"，不想自己管检索和总结 |

## 结论

- 适合需要给 Agent / RAG 应用快速加上"搜网页 + 抽正文 + 爬站"能力的人，尤其是已经在用 LangChain / LlamaIndex，或想通过 MCP 让 Claude / Cursor 联网的场景。
- 先用免费档验证：1,000 credits / 月、不绑卡；上生产前拿自己的真实查询对比 1–2 个同类（Exa、Brave、Firecrawl、Parallel）再定。
- 长文档批量抽取是它的计费优势区；技术长尾搜索和追求最低单价的大流量场景，建议用 Exa / Brave / Parallel 补充或替换。
- 只想要消费级搜索产品、做 SEO 排名监控，或要求零成本跑量：不要选它。

## 参考来源

- 官方：Tavily 官网首页 <https://www.tavily.com/>（访问日期 2026-12-26）
- 官方：Tavily Pricing <https://www.tavily.com/pricing>（访问日期 2026-12-26）
- 官方：Credits & Pricing 文档 <https://docs.tavily.com/documentation/api-credits>（访问日期 2026-12-26）
- 官方：Rate Limits 文档 <https://docs.tavily.com/documentation/rate-limits>（访问日期 2026-12-26）
- 官方：Tavily is Joining Nebius（2026-02-10）<https://www.tavily.com/blog/tavily-is-joining-nebius>（访问日期 2026-12-26）
- 官方：tavily-mcp 仓库 <https://github.com/tavily-ai/tavily-mcp>（访问日期 2026-12-26）
- 第三方：AIMultiple《Agentic Search API Benchmark》<https://research.aimultiple.com/agentic-search/>（2026）
- 第三方：Marquee Data《Tavily Review》<https://marqueedata.com/guide/tavily-review-2027.html>（实测 2026-12-12）
- 第三方：superintelligence-plugins 社区口碑汇总 <https://superintelligence-plugins.com/tools/tavily>（截至 2026-12-15）

## 修订记录

- 2026-12-26 创建
- 2026-12-27 相似产品对比表补 Perplexity Sonar 链接
