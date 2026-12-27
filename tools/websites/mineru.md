---
name: MinerU
type: websites
aliases: ["mineru.net", "MinerU 在线版", "MinerU API", "OpenDataLab MinerU"]
homepage: https://mineru.net/
repo: https://github.com/opendatalab/MinerU
status: active
pricing: freemium
tested: false
verified: 2026-12-26
tags: ["文档解析", "PDF 转 Markdown", "OCR", "RAG 数据准备", "MCP"]
related: []
---

# MinerU

> 一句话定位：上海人工智能实验室开源的文档解析引擎，把 PDF、Office、图片和网页转成 LLM 可读的 Markdown / JSON；mineru.net 是它的在线工作台和 API。

## 它是什么

- 出身：上海人工智能实验室（OpenDataLab）开源项目；核心是 Python 包 `mineru`（CLI / SDK / WebUI / Docker / 私有化），`mineru.net` 是在线工作台与开放 API。
- 当前主线：MinerU 4.5.x（2026 年），GitHub 约 8.57 万 star（2026-12-26）。
- 解决什么问题：把复杂版面文档——多栏、扫描件、拍照倾斜/透视、折页、跨页表格、公式、图表——转成结构化 Markdown / JSON / LaTeX，供 RAG、知识库和 Agent 使用。
- 支持格式（官网口径）：PDF、Word（DOC/DOCX）、PPT/PPTX、Excel、图片、网页 URL；4.x 起 Office / EPUB 等走本地原生解析。
- 许可证：2026-04 的 3.1.0 起从 AGPLv3 改为 **MinerU 开源许可证**（Apache 2.0 + 附加条款：月活跃用户 > 1 亿或月收入 > 2,000 万美元需另行商业授权；基于它对外提供在线服务须显著标注使用了 MinerU）。
- Agent 接入：官方 MCP `https://mcp.mineru.net/mcp`（需 Token）、官方 Skill（`npx skills add opendatalab/MinerU --skill mineru --global --yes`），以及 LangChain、LlamaIndex、Dify、RAGFlow、Flowise 插件。

## 适用场景

- 论文、研报、合同、财报、扫描件转 Markdown 喂给 LLM / 知识库 → 用 standard 或 advanced 档，保留标题层级、表格、公式、图片。
- 中文资料、含大量公式或复杂表格的文档 → 它的强项，跨页表格合并、公式转 LaTeX/MathML。
- 数据不能出内网 → 本地 `pip` / Docker 私有化，默认不上传文档（远程解析需显式开启）。
- 批量转换目录里的 PDF / Office / 图片 → CLI、Python SDK 或 MinerU Skill。
- 在 Claude、Cursor、Dify、RAGFlow 里直接读复杂文档 → 接官方 MCP、Skill 或插件。
- **不适用**：
  - 要原样保留可编辑 Word 排版 → 它是内容抽取，不是版式转换。
  - 只有 CPU 又要求高吞吐线上服务 → standard / advanced 依赖 VLM 与加速器。
  - 要求表格数字绝对准确且不打算人工复核 → 任何文档解析都可能"通顺地错"。

## 核心能力

- 版面理解：多栏阅读顺序还原、去页眉页脚、跨页表格合并、公式识别、表格输出 HTML / Markdown / CSV。
- 扫描与实拍处理：内置 OCR（官方资料称支持 109 种语言）；4.5 起自动矫正旋转、倾斜、透视变形，宽幅折页按折面拆分。
- 解析档位（开源 4.x）：`flash`（最快最轻，只适合粗读/建索引）、`basic`（本地小模型，CPU 可跑）、`standard`（高质量）、`advanced`（更难文档）；Office / EPUB 等非 PDF 走本地 `flash`。
- 科研特化：分子检测、化学反应提取、分子-文本关联（官网与 A4Chemistry 合作主打）。
- 文档库：WebUI 原文与结果双向定位、多语言全文搜索、离线预览 Office。
- 云端 API：精准解析 API（Token、支持批量、输出 Zip 含 Markdown + JSON）与 Agent 轻量解析 API（免 Token 登录、IP 限频、只回 Markdown、单文件较小）。

## 上手与成本

- 开源版：免费。`pip install -U "mineru>=4.0,<5"`（Python 3.11–3.14）；首次运行会下载模型，本地默认不上传。
- 在线网页版：打开 mineru.net 直接上传解析，免安装。
- 云端 API：每个账号每天有免费高优先级解析额度（官方文档不同版次写过 1,000 页 / 2,000 页，以控制台现版为准）；超出后优先级降低；Agent 轻量接口单文件 ≤ 10MB、≤ 20 页。
- 付费套餐：官网 `/pricing` 当前返回 404。第三方聚合站 2026-10-15 抓取的页面显示：Pro 约 $9.90/月（1,000 页/月、含 API、单文件 ≤ 200MB / ≤ 500 页），年付 $59.90；On-premise 询价。下单前以控制台为准。
- 上手难度：**低**（网页版）；**中**（本地部署，需装包、下模型，standard / advanced 建议独显）。
- API 细节：精准解析为异步任务（提交后轮询或回调）；GitHub、AWS 等海外 URL 可能请求超时。

## 优点

- 中文、公式、复杂表格、扫描件解析属同类第一梯队；官方自评 4.5 Standard 在 OmniDocBench 1.6 得 95.71（厂商自测，非独立结果）。
- 开源可私有化、可离线，适配国产算力，适合对数据合规敏感的团队。
- 许可证从 AGPLv3 放宽到 Apache 2.0 基础，普通团队和中小企业商用门槛低。
- 生态最全：MCP、Skill、多语言 SDK、Dify / RAGFlow / LangChain / LlamaIndex / Flowise 都有现成接入。
- 免费路径多：开源版本地解析、网页版、API 每日免费页数都可以先验证效果。

## 局限与坑

- 吃资源：VLM / hybrid 档显存占用高（社区反馈 4GB 显存容易 OOM），CPU 单线程吞吐不占优；官方称 4.5 Basic 比 4.4 快 2–3 倍，但档位间差距仍大。
- 会"通顺地错"：表格数字、阈值、符号可能误判；社区有中文财务表格在 VLM 档字符混淆/乱码的 issue，官方建议改用 pipeline + OCR / Basic 并装中文字体。重要数字必须人工或第二来源核对。
- 文档口径不一致：API 页数上限有 200 页 / 600 页两种写法，免费额度有 1,000 / 2,000 页两种写法，官网 pricing 页 404；集成前看控制台现版。
- 评测带立场：OmniDocBench 是 OpenDataLab 自家基准；第三方榜中公式强、表格分数中等，不要只看官方自测。
- Office / EPUB 等格式只能走本地 `flash`，质量低于 PDF 的 standard 档；复杂 Office 建议先转 PDF 再解析。
- 工程细节坑：Windows 下偶发超时和残留进程；API 额度扣减有异步延迟，可能提交后才提示额度不足。

## 相似产品对比

| 产品 | 与本工具的关键差异 | 什么情况下选它 |
| --- | --- | --- |
| [Marker（Datalab）](https://github.com/datalab-to/marker) | 同为 PDF → Markdown，GPU 下吞吐更高；代码开源但模型权重带商业条款（营收 / 融资超阈值需商用许可） | 有 H100 / B200 级 GPU、批量原生 PDF 追求速度 |
| [Docling（IBM / LF AI & Data）](https://github.com/docling-project/docling) | MIT 许可最宽松，CPU 可跑，直接输出 RAG 分块；中文、公式和表格精度通常不如 MinerU | 想把解析嵌进 Python 管线、许可证要求最宽松 |
| [Mistral OCR](https://docs.mistral.ai/studio/document-processing/basic_ocr) | 闭源 API（约 $4 / 千页，Batch 更低），多语言，返回边界框与置信度，可单容器自托管 | 多语言文档、需要坐标级结构化输出、接受按页付费 |
| [Mathpix](https://mathpix.com) | 公式识别标杆，约 $5 / 千页 + 一次性 setup 费，偏科研与 LaTeX 场景 | 核心需求是公式转 LaTeX、量不大且预算可接受 |

## 结论

- 中文论文、财报、合同、扫描件转 Markdown / JSON，优先试 MinerU：先用网页版或本地 standard 档验证你这类文档的效果，重要数字人工核对。
- 需要私有化、离线、国产算力，或要把解析接进 Dify / RAGFlow / Agent 工作流 → MinerU 是目前最省事的选择之一。
- 只要 Office 原样排版、或要求零错误自动入库 → 不适合，别把 OCR 结果直接当事实来源。
- 一般商用直接用开源版即可；达到超大平台规模（MAU > 1 亿或月收入 > $2,000 万）先联系官方授权。

## 参考来源

- 官方：MinerU 官网 <https://mineru.net/>（访问日期 2026-12-26）
- 官方：MinerU GitHub 仓库与 README <https://github.com/opendatalab/MinerU>（访问日期 2026-12-26）
- 官方：MinerU 生态（MCP / Skill / 插件）<https://mineru.net/ecosystem>（访问日期 2026-12-26）
- 官方：MinerU 4.5.0 发布说明 <https://github.com/opendatalab/MinerU/releases>（访问日期 2026-12-26）
- 官方：Open API 文档 <https://mineru.net/doc/docs/index.html>（访问日期 2026-12-26）
- 第三方：MinerU 定价聚合页（2026-10-15 核查）<https://everythingxiaomi.com/apps/mineru/pricing>
- 第三方：OmniDocBench / marker / docling 等对比数据来自各自 README 与公开评测（2026）

## 修订记录

- 2026-12-26 创建
- 2026-12-27 相似产品对比表补 Marker、Docling、Mistral OCR、Mathpix 链接
