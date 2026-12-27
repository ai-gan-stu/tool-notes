---
name: ModelScope MCP 广场
type: websites
aliases: ["魔搭 MCP 广场", "modelscope.cn/mcp", "ModelScope MCP", "MCP 广场"]
homepage: https://www.modelscope.cn/mcp/
repo: ""
status: active
pricing: free
tested: false
verified: 2026-12-26
tags: ["MCP 目录", "MCP 托管", "中文社区", "Agent 工具", "ModelScope"]
related: ["websites/mcpmarket.md"]
---

# ModelScope MCP 广场（魔搭 MCP 广场）

> 一句话定位：魔搭社区的中文 MCP 目录 + 免费托管平台，1.5 万+ 个 MCP 可以在线挑、在线试，再生成远程 URL 直接接进客户端。

## 它是什么

- 运营方：魔搭社区（ModelScope，阿里云与 CCF 开源发展委员会发起），2025-04-15 上线，是国内最早成规模的 MCP 中文社区之一，上线时约 1,500 个 MCP。
- 组成：**MCP 广场**（浏览、搜索、分类）、**托管服务**（把适合远程调用的 MCP 跑在平台云资源上，给专属 SSE / Streamable HTTP 链接）、**MCP 实验场**（网页端不配客户端直接对话试用）、**MCPBench**（开源评测工具）与教程文档。
- 规模（平台口径）：2026-12-12 魔搭开发者大会称已聚合超 **15,000 个 MCP**，MCP 服务累计调用量超 **28 亿次**；魔搭 Skills 中心称超 8 万个 Skill。
- 两类条目：**Hosted**（可托管部署，给远程 URL，可在实验场试用、可给客户端直连）和 **Local**（只上架配置，需要本地运行，如依赖本地文件的 MCP；实验场无法调用）。
- 上架方式：从 GitHub 仓库快速创建（自动解析 README 里的 STDIO 配置，只支持这种情形）或自定义创建（STDIO / SSE / Streamable HTTP）；远程 HTTP 服务需先有公网地址。
- 覆盖面：搜索、开发者工具、浏览器自动化、文件系统、金融（支付宝交易）、位置服务（高德）、知识管理与记忆、娱乐多媒体等；聚合了支付宝、MiniMax、高德、无影等国内厂商的 MCP，部分为独家首发。

## 适用场景

- 找国内生态的 MCP → 直接在广场按分类或搜索（支付宝、MiniMax、高德、AntV 等）。
- 不想在本地装 Node / Python 环境 → 选 Hosted 条目，点"连接"拿远程 URL，贴进 Cherry Studio、Claude Desktop、Cursor、VS Code 的 MCP 配置。
- 想知道某个 MCP 到底能干什么 → 进 MCP 实验场，配平台模型直接在网页对话调用，不用装任何东西。
- 用 Cherry Studio → 设置里"同步服务器"选魔搭，粘贴令牌可批量拉取账号下已连接的 Hosted 服务（只支持 Hosted）。
- 开发者想发布自己的 MCP → 从 GitHub 仓库创建条目；提供规范 STDIO 配置后平台会做托管检测，通过后可被其他用户直接远程调用。
- **不适用**：
  - 要企业级 SLA、高并发、合规审计 → 免费托管明确不承诺 SLA，应选个人专属云资源或阿里云百炼等企业平台。
  - 想找海外最新、最全的 MCP → 海外目录（[MCP Market](mcpmarket.md)、Glama、mcp.so）覆盖更全。
  - 依赖本地文件、本地软件的 MCP（如 filesystem） → 平台只能展示配置，仍需本地运行。

## 核心能力

- 目录：分类、搜索、合集、榜单，条目标注 Hosted / Local、开发者、协议、调用量与收藏等。
- 托管：免费部署资源生成专属远程 URL（SSE / Streamable HTTP），在客户端 JSON 里填 URL 即可。
- 实验场：网页端直接调用平台上托管的 MCP，支持切换模型，适合先试后接。
- 上架：GitHub 仓库自动解析生成条目；支持自定义传输、环境变量、服务图标等。
- 客户端：通用 MCP JSON 配置；Cherry Studio 一键同步；国内多家客户端已对接。
- OpenAPI：可程序化查询 MCP 服务信息与部署链接，适合脚本 / Agent 调用。
- 生态联动：与魔搭的模型、数据集、Skills 中心、Agent Hub 在同一账号体系内。

## 上手与成本

- 浏览、实验场、调用：**免费**，需要登录魔搭账号。
- 免费托管限制（官方文档《MCP 部署服务使用限制》，2026-12-26 查）：
  - 每位用户最多创建 **20 个**免费部署的 MCP 服务，每个服务最多 **1 个**免费实例。
  - 所有免费部署服务在任意 5 秒窗口内总请求不超过 **500 次**。
  - 单个用户的 MCP 请求数上限 **50,000 次**（包含 `initialize`、`tools/list`、`tools/call` 等所有请求类型）。
  - 官方明确：免费部署资源不适用于高并发场景或对 SLA 有保障要求的线上任务，并会随实时负载动态调整。
- 生产/商业化：选"个人专属云资源"（页面报价/按量）或改用阿里云百炼 MCP 广场。
- 接入步骤：登录 → 进入 Hosted 服务详情 → 点"连接"生成远程 URL → 贴进客户端配置；远程 URL 默认通常为 **24 小时有效**（可设长期有效，具体以服务页为准），且 URL 本身是敏感凭证，不要外泄。
- 上手难度：**低**（浏览、实验场）；**中**（搞清楚 Hosted / Local、URL 有效期、不同客户端配置）。

## 优点

- 全中文界面与文档、国内访问稳定，对中文用户最友好。
- "目录 + 托管 + 实验场"闭环：看到即可试，试完拿 URL 接入，省去本地装环境。
- 国内生态丰富：支付宝、MiniMax、高德、AntV 等独家或首发 MCP，贴合国内工具链。
- 个人原型成本为零：免费托管 + 免费模型实验场；Cherry Studio 一键同步省事。
- 规模与活跃度有官方口径支撑：15,000+ MCP、累计调用超 28 亿次（2026-12）。

## 局限与坑

- 免费托管硬限制多：20 个服务、单实例、5 秒窗口 500 次、单用户 50,000 次，且随负载调整；官方不建议用于生产，不能当企业服务用。
- 远程 URL 默认 24 小时过期，过期后连接失败；要长期用需重新生成或手动设长期有效。URL 本身就是凭证，泄露等于被白嫖/滥用。
- 条目质量参差：以社区提交和自动解析为主，没有统一的质量评分或安全审计；部分服务页面有"链接失败""用了一段时间出错""401，需要把 Authorization 放请求参数而不是请求头"等反馈。
- 托管部署偶发失败且报错不明确：GitHub issue 有反复报 `unexpected end of JSON input`（最终定位是 STDIO 配置未用包管理器命令）、外部 OAuth Streamable HTTP 服务配置后仍显示不可部署等案例，失败原因页面未必给出。
- Local 条目只是展示配置，实验场调用不了；高德、Figma、Mastergo 等部分服务仍需自备第三方 API Key。
- 数量口径不能与海外目录直接横比（是否含 Local 条目、重复项、客户端等统计维度不同）。
- 与魔搭账号强绑定；团队协作、权限、审计能力弱于企业平台。

## 相似产品对比

| 产品 | 与本工具的关键差异 | 什么情况下选它 |
| --- | --- | --- |
| [阿里云百炼 MCP 广场](https://help.aliyun.com/zh/model-studio/mcp-introduction) | 阿里云企业级平台：One Key 统一鉴权、按量后付费、KMS 加密、权限与审计等企业能力，服务少而精选 | 企业生产、高并发、需要 SLA 和云上权限体系 |
| [MCP Market](mcpmarket.md) | 海外商业目录 + Hub 托管 + Skills 管理，英文为主，官网口径约 6.4 万 servers；强在工具包、团队权限、OAuth 连接 | 找海外 MCP、需要团队工具包与版本管理，能接受英文和美元计费 |
| [mcp.so](https://mcp.so) | 独立社区目录，2026-12-26 显示 21,327 个 MCP servers，详情页给可直接复制的客户端配置；本身不托管 | 找具体 MCP 的接入配置、补充海外生态，不需要平台托管 |
| [Glama](https://glama.ai/mcp/servers) | 2026-12 显示 15.3 万+ 条目，按 license / quality / maintenance 评级并开放 API；不托管 | 需要按许可证、质量、维护活跃度筛选，或程序化拉目录数据 |

## 结论

- 国内个人或小团队找 MCP、想不装环境快速接入：魔搭 MCP 广场是首选入口，中文、免费、能托管能试。
- 它适合原型与轻量使用；要上生产、高并发或要 SLA，直接换个人专属云资源或阿里云百炼。
- 选 Hosted 服务先看是不是认得的官方/维护方；涉及支付、地图账号等敏感能力的 MCP，先确认权限范围和凭证。
- 海外 MCP 覆盖不如 MCP Market / Glama，两个库搭配用即可。

## 参考来源

- 官方：ModelScope MCP 广场 <https://www.modelscope.cn/mcp/>（访问日期 2026-12-26）
- 官方：MCP 部署服务使用限制 <https://www.modelscope.cn/docs/mcp/limits>（访问日期 2026-12-26）
- 官方：Creating MCP Services <https://www.modelscope.cn/docs/mcp/create>（访问日期 2026-12-26）
- 官方：魔搭开发者大会发布（2026-12-12，15,000+ MCP / 28 亿次调用）<https://www.modelscope.cn/posts/440425>（访问日期 2026-12-26）
- 官方：ModelScope MCP Server 示例页（Hosted、24 小时有效）<https://modelscope.cn/mcp/servers/modelscope/modelscope-mcp-server>（访问日期 2026-12-26）
- 官方：阿里云开发者社区《魔搭上线最大 MCP 中文社区》（2025-04-15）<https://developer.aliyun.com/article/1661022>
- 第三方：ModelScope GitHub issues #1809、#1823（托管部署问题，2026-10）

## 修订记录

- 2026-12-26 创建
- 2026-12-27 相似产品对比表补阿里云百炼 MCP 广场链接
