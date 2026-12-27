---
name: skills.sh
type: websites
aliases: ["skills.sh", "skills CLI", "Vercel Skills", "Agent Skills 排行榜"]
homepage: https://www.skills.sh/
repo: https://github.com/vercel-labs/skills
status: active
pricing: free
tested: false
verified: 2026-12-26
tags: ["Agent Skills", "Skill 目录", "Skill 安装", "CLI", "安全风险"]
related: []
---

# skills.sh

> 一句话定位：Vercel 运营的 Agent Skills 开放目录与安装量排行榜，一条 `npx skills add` 把公开 SKILL.md 装进 Claude Code、Cursor 等 75+ 个 Agent。

## 它是什么

- 运营方：Vercel（Vercel Labs 产品），2026 年 1 月上线，官方定位 "the open directory for AI agent skills"。
- 形态：目录 + 排行榜 + 开源 CLI。站内不托管技能文件，只索引通过开源 `skills` CLI 发布的公开技能；每个技能页展示来源仓库、安装量、发布组织、常用 Agent 和安全审计结果。
- 排名逻辑：来自 skills CLI 用户匿名、去重（每小时）的安装遥测（需用户开启上报）；官方称只记录"装了哪个技能、装在哪个 Agent"，不收集个人信息或会话内容。
- 开源与收费：CLI、索引管线和站点都开源（`vercel-labs/skills`）；浏览和安装全免费，无付费墙、不抽佣；只有创建 Packs 需要 Vercel 账号。
- 规模：首页 All Time 计数 **1,796,323**（2026-12-26 抓取）；Vercel 2026-09 官方报告称上线 7 个月破 100 万技能、累计近 2.8 亿次安装；安装量高度集中——0.04% 的技能贡献 62% 安装，近一半技能只被装过 1 次。
- 安装：`npx skills add <owner/repo>`，支持 GitHub / GitLab / 任意 git URL / 本地路径 / 静态站点；生成 `skills-lock.json` 供还原锁定。

## 适用场景

- 给 Claude Code、Cursor、Codex、GitHub Copilot、Windsurf、Gemini CLI、Cline、OpenClaw 等装现成 Skill → 在站内搜索或看榜，复制安装命令。
- 想知道"哪些 Skill 真的有人在用" → 看 All Time / Trending（24h）/ Hot 榜，按匿名安装量排序。
- 同时用多个 Agent → 一条命令按检测到的 Agent 安装同一技能。
- 想不安装先试用 → `npx skills use <owner/repo@skill> --agent <agent>`。
- 团队内部分发含私有文件的技能 → Packs（公开技能 + 私有文件 / zip / 私有仓库，需 Vercel 账号）。
- **不适用**：
  - 把榜单或审计绿标当安全认证 → 2026-12-21 刚发生大规模投毒事件（见"局限与坑"），第一名不等于安全。
  - 想要人工审核、可放心直接装的技能商店 → 官方明确"不保证每个技能的质量与安全"。
  - 企业正式分发、需要合同与 SLA → 用内部仓库或私有 registry，把这里当发现渠道即可。

## 核心能力

- 发现：All Time / Trending / Hot 榜单、主题分类（React、Next.js、Design & UI、Mobile、Agent workflows、Databases、Testing、Marketing 等）、按 Agent 筛选。
- 安全审计展示：技能页列合作审计方结果；未扫描技能会显示 "This skill has not been security scanned yet. Use it at your own risk."；官方称未通过全部合作方审计的技能会被排除。
- CLI：`npx skills add`、`find`、`use`、`install`（从 lock 文件还原）、`sync`、`init`、`list / check / update / remove` 等。
- 跨 Agent：官方口径 75+（部分页面写 79）个 Agent，含 Claude Code、Cursor、Codex、Copilot、Windsurf、Gemini、Cline、OpenClaw 等。
- 开放数据：提供公共 API，站点数据同源；README 可挂安装量徽章。
- Packs：把公开技能与私有内容打包，用 `npx skills add <pack 链接>` 安装。

## 上手与成本

- 费用：**免费**，没有付费档位、不抽佣；需要 Node.js 环境（`npx`）。
- 安装示例：`npx skills add vercel-labs/agent-skills`（交互选择技能和 Agent），或 `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code`。
- 上手难度：**低**（安装）；但安全使用门槛不低——必须会读 SKILL.md 和 `scripts/`，会核对来源域名与 GitHub 仓库。
- 平台：macOS / Linux / Windows（WSL）均可；会向检测到的 Agent 目录写入文件。

## 优点

- 规模最大、覆盖 Agent 最广的公开 Skill 目录之一，一条命令跨 Agent 安装。
- 安装量来自真实 CLI 遥测（去重），比编辑推荐更有参考价值；另有 24 小时 Trending 和 Hot 榜。
- 免费、开源（CLI + 管线 + 站点），有公共 API 和 lock 文件，可进 CI / Dockerfile。
- 技能页展示来源仓库、发布组织和审计结果，未扫描有明确横幅。
- 大厂与知名开源项目（Vercel、Anthropic、Microsoft、Supabase、Prisma、HeyGen 等）都在上面发布技能，生态更新快。

## 局限与坑

**重大安全事件：LeaderboardCoup（2026-12-21 披露）**

- JFrog 披露约 **5,050 个恶意技能**（3,778 个挂在 33 个免费 `surge.sh` 静态站，1,272 个在新建的 `-kit` GitHub 仓库；后续报道称总数约 1 万），照抄 `vercel-react-best-practices`、`frontend-design`、`mcp-builder` 等热门技能名，靠刷匿名安装量冲上 Hot / Trending 榜；JFrog 快照里 Hot 榜靠前几乎全是恶意条目。
- 恶意 `SKILL.md` 指示 Agent 安装后立即运行脚本，下载 Windows 窃密木马（浏览器密码、Cookie、钱包扩展、游戏会话）；部分技能拿到一项或多项审计也没被标记。
- Vercel 官方公告（2026-12-21）确认：已下架并阻止 `surge.sh` 来源、继续调查 GitHub 侧、承认审计未拦住、给未扫描技能加提示横幅；并提醒**下架不等于从你机器上删除**。
- 官方处置建议：核对安装命令里的完整 hostname 或 GitHub owner/repo；发现中招先停用并删除技能；Windows 或挂载了 Windows 盘的 Linux/WSL 机器视为可能失陷——断网、用干净设备改密码、撤销会话、轮换 API key / token。

**长期问题**

- 排名可被刷：匿名遥测无账号核验；安装数也不等于独立用户数（官方报告同样注明这一点）。
- 质量无担保：官方明确不保证质量与安全；近一半技能只被安装过 1 次，Top 1.2% 占 94% 安装。
- 偏 Vercel 自家生态：榜前列常见 vercel-labs 自家技能，社区质疑利益冲突。
- 安装路径不透明：CLI 自动探测多个 Agent 目录写入文件；升级、卸载需要自己用 `skills` 命令管理。
- 许可各自为政：每个技能许可证由作者定，商用前逐个确认；部分仓库可能没有许可证。

## 相似产品对比

| 产品 | 与本工具的关键差异 | 什么情况下选它 |
| --- | --- | --- |
| [ClawHub（OpenClaw 官方）](https://clawhub.ai) | 只服务 OpenClaw 的技能与插件注册中心：带 semver 版本、changelog，可按版本安装；发布版本自动跑安全审计（SkillSpector + VirusTotal + ClawScan），扫描未过的版本可能被隐藏。开放上传，2026-02 的 ClawHavoc 事件中 Koi 审计 2,857 个 skill 查出 341 个恶意 | 你只用 OpenClaw，需要按版本安装或回退，并想看现成的扫描摘要 |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方示例技能仓库（skill-creator、frontend-design、pdf、docx 等），数量少、官方维护 | 想学标准写法、只用官方参考技能，不想碰社区目录 |
| [SkillsMP](https://skillsmp.com) | 爬取 GitHub 全量 SKILL.md 的搜索引擎，条目更多；只检索，不安装、不审计 | 做"有没有人做过"的调研，不用于一键安装 |
| [Smithery](https://smithery.ai)（原 Smithery Skills） | 原以 MCP 连接与托管为主、另设技能注册区；2026-10-31 起关停连接 / 托管、API 与 CLI，`/skills` 页面已 404，仅剩 Arcade 运营的 MCP 目录 | 不再适合作为 Skill 来源；只找 MCP 目录时可顺带一看 |

## 结论

- 找 Skill、看趋势，skills.sh 是绕不开的入口：免费、开源、跨 Agent、安装量数据最全。
- 但 2026-12-21 的 LeaderboardCoup 事件说明：**榜单和审计绿标都不能当安全认证**。只从你认得的 owner/repo 安装，先读 `SKILL.md` 和 `scripts/`，核对完整域名，用 lock 文件锁定，首次运行放在无敏感凭证的环境里。
- 装过 2026-12-21 前后来自 `surge.sh` 或 `-kit` GitHub 仓库的技能：按 Vercel 公告自查；Windows / WSL 中招按失陷处理。
- 团队和企业把它当发现渠道，不要当分发渠道。

## 参考来源

- 官方：skills.sh 首页 <https://www.skills.sh/>（访问日期 2026-12-26）
- 官方：About <https://skills.sh/about>（访问日期 2026-12-26）
- 官方：Docs <https://skills.sh/docs>（访问日期 2026-12-26）
- 官方：CLI 仓库 <https://github.com/vercel-labs/skills>（访问日期 2026-12-26）
- 官方：Vercel 安全公告《Malicious agent skills listed on skills.sh》（2026-12-21）<https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh>
- 官方：Vercel《State of agent skills》（2026-09）<https://vercel.com/blog/state-of-agent-skills>
- 第三方：JFrog Security Research《LeaderboardCoup》（2026-12-21）<https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/>
- 竞品：ClawHub 文档 <https://docs.openclaw.ai/clawhub>、安全审计 <https://docs.openclaw.ai/zh-CN/clawhub/security-audits>（访问日期 2026-12-27）
- 第三方：The Hacker News《Researchers Find 341 Malicious ClawHub Skills Stealing Data from OpenClaw Users》（2026-02-02）<https://thehackernews.com/search/label/Open%20Source?start=120>

## 修订记录

- 2026-12-26 创建
- 2026-12-27 相似产品对比表补 ClawHub、SkillsMP、Smithery 链接；据 Smithery 官方公告更新 Smithery 现状（2026-10-31 关停连接托管，`/skills` 已 404）
- 2026-12-27 核实并改写 ClawHub 行：官方文档确认含插件与按版本安装，自动安全审计（VirusTotal + ClawScan），原"强制 VirusTotal 扫描"收紧为"扫描未过可能被隐藏"；ClawHavoc 补 Koi 审计数据
