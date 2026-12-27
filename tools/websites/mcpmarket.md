---
name: MCP Market
type: websites
aliases: ["mcpmarket.com", "MCP 市场", "MCP Market Hub", "MCP Market 每日榜单"]
homepage: https://mcpmarket.com/zh
repo: ""
status: active
pricing: freemium
tested: false
verified: 2026-12-26
tags: ["MCP 目录", "MCP 服务器发现", "Agent Skills", "MCP 客户端", "工具导航"]
related: ["websites/modelscope-mcp.md"]
---

# MCP Market

> 一句话定位：收录 MCP 服务器、客户端和 Agent Skills 的目录站，带中文界面和每日榜单，适合按分类或关键词找现成的 MCP / Skill。

## 它是什么

- 运营方：Sitka Labs（加拿大公司，服务条款写明，适用不列颠哥伦比亚省法律）。
- 两种形态：公开目录（免登录浏览）＋ 注册后使用的付费工作区 **Hub**（`app.mcpmarket.com`，托管与团队管理）。
- 收录对象：MCP 服务器（官方 / 精选 / 热门 / 最新）、MCP 客户端、Agent Skills，按开发者工具、生产力、数据分析、浏览器自动化、数据库等 20 多个分类组织。
- 数据来源：以社区提交的 GitHub 仓库 URL 为主，叠加平台抓取和自动生成页面；各类来源的具体比例官网未公开。
- 规模：2026-12-26 首页显示约 6.4 万个 servers，但同一天提交页写 35K+ servers、200K+ skills，两处口径不一致。
- 你给的 `/zh/daily` 是**每日榜单归档**：每天 10 个服务器，页面自述"基于社区提交和互动信号生成的每日排名"，可回看往期（当日页面列表至少回溯到 2026-11-27）。

## 适用场景

- 知道用途但不知道名字：按分类逛，或搜"浏览器 / 数据库 / 搜索"等关键词 → 找到候选 MCP。
- 追新：看"最新 MCP 服务器"或 `/zh/daily` 每日 10 个 → 快速扫一遍新出现的东西。
- 选客户端：在 MCP 客户端目录里对比 Claude Desktop、Cursor、Cherry Studio 之外的选择。
- 找 Agent Skills：从热门或全部 Skills 列表按分类找。
- 对比热度：卡片右侧数字（口径未标注）可做粗略参考，点进详情页看仓库再判断。
- 统一托管和团队分发：用 Hub 把多个 MCP 和 Skills 打包成 toolkit，通过一条命令同步到 Claude Code、Cursor 等客户端。
- **不适用**：
  - 需要权威元数据或安全背书的场景 → 用官方 MCP Registry、Docker MCP Catalog，或自己审计。
  - 想找闭源或从未提交过的工具 → 收录入口以 GitHub 仓库为主，覆盖不全。
  - 想按"真实体验 / 可靠性"筛选 → 站点没有独立评测或安全评分。

## 核心能力

- 多维入口：官方、精选、热门（排行榜）、最新、分类浏览、搜索。
- 每日榜单 `/zh/daily`：每天 10 个服务器，带往期归档。
- 详情页：简介、分类、仓库 / 官网入口、接入信息（需逐条点开）。
- MCP 客户端目录与 Agent Skills 目录。
- 中文界面（路径加 `/zh`），另有日语、西班牙语等。
- Hub：从 GitHub / npm / PyPI / Docker 部署自定义 MCP，OAuth / API Key 连接，工具包（toolkit）打包，Skill 版本管理，团队角色与按用户凭据，调用量 / 错误 / 延迟观测。

## 上手与成本

- 浏览目录：免费、免登录，网页直接打开。
- Hub（官方文档，2026-12-26 查）：
  - Free $0：1 用户、3 个目录 MCP、1 个自定义 MCP、1,000 次工具调用 / 月、3 个 Skills。
  - Pro $19 / 月：10 个 MCP、50,000 次调用 / 月、100 个 Skills、30 天版本历史。
  - Team $149 / 月：含 5 用户（每增 1 人 $9），不限 MCP，250,000 次共享调用 / 月；仅老订阅者可开，不支持套餐切换。
- 对工具作者（非普通使用者）：第三方评测 Gappsy（2026-12-09 核查）记录付费上架 $29 一次性、24 小时内审核，需提交 GitHub 仓库 URL；是否保留免费审核队列、时效多久官网没写明，提交前以提交页为准。
- 上手难度：**低**。打开就能用；真正的门槛是在海量条目里判断哪个可用。

## 优点

- 免费、免登录、有中文界面，是中文用户上手成本最低的 MCP 目录之一。
- 覆盖全：MCP、客户端、Agent Skills 一处搞定；官方 / 精选 / 热门 / 最新 / 每日多套入口，适合探索式找工具。
- 每日榜单按天归档，适合当"每天扫一眼新工具"的固定入口。
- Hub 是它与多数纯目录的差异点：能托管、组合、团队共享，不只是复制配置。

## 局限与坑

- 条目质量参差：大量自动生成的长尾页面，**被收录 ≠ 能用 ≠ 有人在维护**；不要只看 star 或热度数字。
- 统计口径不透明：首页、提交页的数量对不上；卡片右侧数字没有说明是 star 还是使用量。
- 排名和标识不是评测：热门榜与每日榜基于社区互动信号；第三方评测称付费上架可获 Official 标识，站点也不提供独立安全评分。
- 安全要自己把关：MCP 目录行业整体缺乏强制审查，用前看源码、issue 和权限范围；不要把目录当作安全背书。
- 商业内容混排：广告位（第三方评测记录全站 $2,999 / 30 天、详情页侧栏 $599 / 30 天）、付费上架和技能商店都在同一个站里，结果页需要自己过滤。
- 容易进错站：`mcpmarket.cn` 是另一个独立中文站（自称"MCP市场"），与 `mcpmarket.com` 不是同一站点，搜中文名时注意域名。
- 中文页面是翻译体，个别标题生硬；关键描述可对照英文原页。

## 相似产品对比

| 产品 | 与本工具的关键差异 | 什么情况下选它 |
| --- | --- | --- |
| [Glama](https://glama.ai/mcp/servers) | 同为大型 MCP 目录（2026-12-26 页面显示 15.3 万+），每个服务器标 license / quality / maintenance 评级，开放目录 API；没有 Hub 托管 | 想按许可证、维护活跃度先筛一遍，或需要 API 拉目录数据 |
| [mcp.so](https://mcp.so) | 社区目录，2026-12-26 显示 21,327 个 MCP servers，详情页直接给 Claude / Cursor / VS Code 等客户端的可复制配置，另有 clients、skills、CLI 工具、loops 栏目 | 已经有目标、想直接复制配置接进客户端；或想顺带看 CLI 工具和可复用工作流 |
| [PulseMCP](https://www.pulsemcp.com) | 定位"跟进 MCP 动态"，聚合目录 + The Agentic Loop 新闻通讯 | 主要想追生态新闻和更新，而不是按分类逛目录 |
| [官方 MCP Registry](https://modelcontextprotocol.io/registry/about) | 协议官方维护的元数据注册表，命名空间校验更严，是许多目录的数据上游；只做登记，不做体验点评 | 要权威命名与元数据做程序化对接，或核实某个服务器是否官方登记 |
| [mcpmarket.cn（MCP市场）](https://mcpmarket.cn) | 另一个独立中文站，自称收录 40,000+ servers，和 mcpmarket.com 不是同一家 | 想找中文社区型目录时可以看，但别和本站混为一谈 |

## 结论

- 想快速找 MCP / Skills / 客户端，或每天扫一眼新工具，把它当**入口目录**用：免费、中文、免登录，效率高。
- 别让它替你拍板：候选选定后回到 GitHub 仓库看最近提交、issue 和权限，安全敏感场景优先官方 Registry、Docker MCP Catalog 或自建审计。
- 只是浏览不需要注册付费；确实需要托管自定义 MCP、版本化 Skills 或团队共享时再评估 Hub，先用免费额度试。

## 参考来源

- 官方：MCP Market 中文首页 <https://mcpmarket.com/zh>（访问日期 2026-12-26）
- 官方：每日 MCP 快照归档 <https://mcpmarket.com/zh/daily>（访问日期 2026-12-26）
- 官方：2026-12-26 每日榜单 <https://mcpmarket.com/zh/daily/top-mcp-server-list-december-26-2026>（访问日期 2026-12-26）
- 官方：MCP Market Hub 介绍 <https://mcpmarket.com/zh/hub>（访问日期 2026-12-26）
- 官方：服务条款（运营方 Sitka Labs）<https://mcpmarket.com/terms>（访问日期 2026-12-26）
- 官方：套餐与价格 <https://docs.mcpmarket.com/docs/billing/plans-and-pricing>（访问日期 2026-12-26）
- 官方：提交页 <https://mcpmarket.com/submit>（访问日期 2026-12-26）
- 第三方：Gappsy《MCP Market review (2026)》<https://www.gappsy.com/directories/mcp-market>（该站 2026-12-09 核查）
- 竞品：Glama <https://glama.ai/mcp/servers>、mcp.so <https://mcp.so>、PulseMCP <https://www.pulsemcp.com>、mcpmarket.cn <https://mcpmarket.cn>（访问日期 2026-12-26）

## 修订记录

- 2026-12-26 创建
- 2026-12-27 相似产品对比表补官方 MCP Registry、mcpmarket.cn 链接
