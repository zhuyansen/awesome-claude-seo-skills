# Awesome Claude SEO Skills

[English](README.md)

给 Claude Code、Codex 等 agent 用的开源 **Claude SEO skill、SEO MCP 服务和 GEO 工具**:综合 SEO skill、审计、关键词研究、Search Console 与 SEO 数据 MCP、AI 搜索可见性、内容写作和外链建设。共 357 个仓库,每个都由 [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top) 读过 README 并做了安全评级。

带类型筛选的在线页面:**[https://agentskillshub.top/best/seo-tools/](https://agentskillshub.top/best/seo-tools/)** · 每 8 小时刷新

## 到底装哪个

我们实跑了其中 13 个(11 个出了结果),结论如下。[完整实测结果](#tested)在下面。

- 🥇 **只想装一个 SEO 审计 skill: [aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)**  
  唯一一个找全 16 个埋入问题的工具，包括 HTTP 头里的 noindex 和孤立页，没说错一处。这和什么都不装的 Claude Code 打平，用时 5 分钟而不是 2 分钟；它多给的是固定的审计流程和分好优先级的报告。
- 🥈 **想要能反复跑的爬虫: [squirrelscan](https://github.com/squirrelscan/squirrelscan)**  
  约一分半钟找到 16 个里的 15 个，没说错一处；是本地命令行工具，310 多条固定规则，下次跑查的还是同样的东西。漏掉的是指向 404 的 hreflang。
- 🥉 **想装得最轻: [marketingskills](https://github.com/coreyhaines31/marketingskills)**  
  它的 seo-audit skill 是一份清单，由 Claude Code 照着用 curl 检查：约一分钟找到 16 个里的 15 个，没说错一处。漏掉的是写在 HTTP 头里的 noindex。

**这几个的报告要对照页面核实:** seo-audit-skill (64 条里说错 6 处，例如把重定向当成重复页面); seo-ops (robots.txt 和重定向两项检查判了通过，其实测试站都不合格); claude-seo (跳过了被 robots 屏蔽的博客，又说每页都有 viewport).

不管选哪个：什么都不装的 Claude Code 两分钟就找全了 16 个。拿工具审预发布站之前，先确认它连得上：13 个里有 3 个一律拒绝内网地址。

*排名规则：先看找到几个埋入问题，再看说错几处，最后看耗时。每个工具跑一次，测试站是我们自己搭的。这套题排不出比对照组更好的工具：什么都不装的 Claude Code 两分钟找全 16 个、没说错一处。*


## 这些工具长什么样

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧰 综合 SEO Skill</b><br><sub>93 个仓库</sub><br><br><a href="https://github.com/devkindhq/github-seo-skill"><img src="assets/previews/devkindhq__github-seo-skill.jpg" width="260" alt="devkindhq/github-seo-skill"></a><br><sub>一个 skill 或 agent 包办审计、关键词、内容和技术检查。</sub><br><a href="#type-suite"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🩺 站点与页面审计</b><br><sub>48 个仓库</sub><br><br><a href="https://github.com/AgriciDaniel/jev-seo"><img src="assets/previews/AgriciDaniel__jev-seo.jpg" width="260" alt="AgriciDaniel/jev-seo"></a><br><sub>抓取站点或读取页面,列出要修的问题。</sub><br><a href="#type-audit"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔎 关键词与排名研究</b><br><sub>19 个仓库</sub><br><br><a href="https://github.com/ogentoai/bloodseo"><img src="assets/previews/ogentoai__bloodseo.jpg" width="260" alt="ogentoai/bloodseo"></a><br><sub>找词、估算搜索需求、跟踪排名。</sub><br><a href="#type-research"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🔌 SEO 数据 MCP 与监控面板</b><br><sub>37 个仓库</sub><br><br><a href="https://github.com/duckduckdeploy/openseo"><img src="assets/previews/duckduckdeploy__openseo.jpg" width="260" alt="duckduckdeploy/openseo"></a><br><sub>把 Search Console、抓取和 SEO 数据库的数据交给 agent,以及自托管面板。</sub><br><a href="#type-data_mcp"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🤖 GEO 与 AI 搜索可见性</b><br><sub>69 个仓库</sub><br><br><a href="https://github.com/Albert-Weasker/niubigeo"><img src="assets/previews/Albert-Weasker__niubigeo.gif" width="260" alt="Albert-Weasker/niubigeo"></a><br><sub>在 AI 回答里的可见性:GEO、AEO、引用追踪。</sub><br><a href="#type-geo"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>✍️ SEO 内容写作</b><br><sub>32 个仓库</sub><br><br><a href="https://github.com/alexsorokoletov/seo-quality-rater"><img src="assets/previews/alexsorokoletov__seo-quality-rater.jpg" width="260" alt="alexsorokoletov/seo-quality-rater"></a><br><sub>为排名而写的文章、大纲和页面文案。</sub><br><a href="#type-content"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🔗 外链建设与外链审计</b><br><sub>7 个仓库</sub><br><br><a href="https://github.com/m4mansoor/seo-agent"><img src="assets/previews/m4mansoor__seo-agent.jpg" width="260" alt="m4mansoor/seo-agent"></a><br><sub>外链与媒体机会、目录提交,以及外链来源检查。</sub><br><a href="#type-links"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>📣 含 SEO 的营销合集</b><br><sub>52 个仓库</sub><br><br><a href="https://github.com/BeatAPI/BeatCMO"><img src="assets/previews/BeatAPI__BeatCMO.jpg" width="260" alt="BeatAPI/BeatCMO"></a><br><sub>SEO 只是其中一部分的综合营销合集。</sub><br><a href="#type-marketing"><b>查看列表 →</b></a></td>
</tr>
</table>

## 目录

- [🧪 端到端实测](#tested)
- [🧰 综合 SEO Skill](#type-suite) (93)
- [🩺 站点与页面审计](#type-audit) (48)
- [🔎 关键词与排名研究](#type-research) (19)
- [🔌 SEO 数据 MCP 与监控面板](#type-data_mcp) (37)
- [🤖 GEO 与 AI 搜索可见性](#type-geo) (69)
- [✍️ SEO 内容写作](#type-content) (32)
- [🔗 外链建设与外链审计](#type-links) (7)
- [📣 含 SEO 的营销合集](#type-marketing) (52)

## 什么样的仓库能上榜

1. 用 agent 做 SEO,或让站点在 AI 回答里被找到、被引用,是它的主要用途。只是对 SEO 友好的站点模板、没有 agent 接口的 SEO 产品、改了名的别人的仓库不算。
2. 它是能安装或运行的软件,不是链接合集或空仓库。
3. 它有 README。没有 README 就没法评级。
4. 50 星及以上只看是否切题;50 星以下还要过 README 质量线(展示效果、一条命令上手、说清产出、文档完整),并且至少 5 星。

这些问题由决策模型逐个读 README 回答,不是人工挑选。卡在线上的仓库可能判到任一边,归错了请提 issue。

<a id="tested"></a>
## 🧪 端到端实测

2026-11-11 我们实跑了其中 13 个，11 个交出了审计报告。每个审同一个测试网店：9 个页面，放在用完即删的沙箱里（拒绝内网地址的 3 个工具在 2026-11-12 改审公网副本），埋了 16 个问题：robots.txt 屏蔽整个博客、一个 meta 里的 noindex 和一个 HTTP 头里的 noindex、canonical 指向首页、缺 title、标题和描述重复、断链、sitemap 里有 404、JSON-LD 格式错误、图片缺 alt、缺 H1、缺 viewport、主菜单链接两跳重定向、孤立页、hreflang 指向 404。由 Claude Code（Claude Opus 5.5）按各自 README 安装并跑审计；评审是 Claude Opus 5.5，拿到整个站点，三遍取多数，每一处说错都人工核对过。不装任何工具的 Claude Code 做了同样的事，作为对照。

**发现:** 没有工具超过对照组。什么都不装的 Claude Code 约 2 分钟找全 16 个埋入问题，没说错一处；1 个工具和它打平，没有更好的。工具之间的差别在于：6 个说错了站点上的事实，最常见的是把不合格的检查判成通过；3 个遵守 robots.txt，因而漏掉了被屏蔽的博客上的四个问题；还有 3 个一律拒绝内网地址，只能审公网副本。

| # | 工具 | ★ | 找到埋入问题（共 16 个） | 说错几处 | 报出问题数 | 耗时 |  |
|---|---|---|---|---|---|---|---|
| 1 | [aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | 3,123 | 16/16 | 0 | 33 | 5 分钟 | [证据](https://agentskillshub.top/best-runs/seo/aaron-he-zhu__aaron-marketing-skills.html) |
| 2 | [Agentic-SEO-Skill](https://github.com/Bhanunamikaze/Agentic-SEO-Skill) | 1,046 | 16/16 | 2 | 44 | 18 分钟 | [证据](https://agentskillshub.top/best-runs/seo/Bhanunamikaze__Agentic-SEO-Skill.html) |
| 3 | [marketingskills](https://github.com/coreyhaines31/marketingskills) | 59,621 | 15/16 | 0 | 25 | 1 分钟 | [证据](https://agentskillshub.top/best-runs/seo/coreyhaines31__marketingskills.html) |
| 4 | [squirrelscan](https://github.com/squirrelscan/squirrelscan) | 311 | 15/16 | 0 | 33 | 2 分钟 | [证据](https://agentskillshub.top/best-runs/seo/squirrelscan__squirrelscan.html) |
| 5 | [seo-ops](https://github.com/tigerless-labs/seo-ops) | 986 | 13/16 | 2 | 24 | 2 分钟 | [证据](https://agentskillshub.top/best-runs/seo/tigerless-labs__seo-ops.html) |
| 6 | [seo](https://github.com/iannuttall/seo) | 616 | 12/16 | 0 | 16 | 1 分钟 | [证据](https://agentskillshub.top/best-runs/seo/iannuttall__seo.html) |
| 7 | [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | 11,602 | 12/16 | 2 | 48 | 5 分钟 | [证据](https://agentskillshub.top/best-runs/seo/zubair-trabzada__geo-seo-claude.html) |
| 8 | [claude-seo](https://github.com/AgriciDaniel/claude-seo) | 27,956 | 12/16 | 3 | 44 | 6 分钟 | [证据](https://agentskillshub.top/best-runs/seo/AgriciDaniel__claude-seo.html) |
| 9 | [geo-optimizer-skill](https://github.com/Auriti-Labs/geo-optimizer-skill) | 1,278 | 9/16 | 3 | 37 | 6 分钟 | [证据](https://agentskillshub.top/best-runs/seo/Auriti-Labs__geo-optimizer-skill.html) |
| 10 | [seo-audit-skill](https://github.com/seo-skills/seo-audit-skill) | 667 | 9/16 | 6 | 64 | 1 分钟 | [证据](https://agentskillshub.top/best-runs/seo/seo-skills__seo-audit-skill.html) |
| 11 | [agentic-seo](https://github.com/addyosmani/agentic-seo) | 333 | 0/16 | 0 | 5 | 1 分钟 | [证据](https://agentskillshub.top/best-runs/seo/addyosmani__agentic-seo.html) |

**未能实测:** seo-audit-skill (它拒绝内网地址，所以改在公网副本上跑；在那里它的站点审计停了：必须有 Google PageSpeed Insights API key，我们没给。); open-seo (它的审计在 OpenSEO 自己的服务器上跑，还要登录 OpenSEO 账号，所以审不了不在公网上的站点。)

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/seo-runs/RESULTS.md) · [https://agentskillshub.top/best/seo-tools/#test-results](https://agentskillshub.top/best/seo-tools/#test-results)

<a id="type-suite"></a>
## 🧰 综合 SEO Skill

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-suite)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Ryze-AI-Adgent/seo-skills"><img src="assets/previews/Ryze-AI-Adgent__seo-skills.gif" width="260" alt="Ryze-AI-Adgent/seo-skills"></a><br><sub><a href="https://github.com/Ryze-AI-Adgent/seo-skills">Ryze-AI-Adgent/seo-skills</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/tipsai/product-seo"><img src="assets/previews/tipsai__product-seo.jpg" width="260" alt="tipsai/product-seo"></a><br><sub><a href="https://github.com/tipsai/product-seo">tipsai/product-seo</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/onlineopti/seo-skills-ai"><img src="assets/previews/onlineopti__seo-skills-ai.jpg" width="260" alt="onlineopti/seo-skills-ai"></a><br><sub><a href="https://github.com/onlineopti/seo-skills-ai">onlineopti/seo-skills-ai</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37.5k | Claude Code 的通用 SEO 技能，包含技术 SEO、E-E-A-T、schema、GEO/AEO、代理准备、外链、本地 SEO、电商、国际 SEO… | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/claude-seo/) |
| [Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) | 13.2k | 开源 SEO MCP server 与 SEO、GEO skills，支持 Claude 进行关键词研究、排名跟踪、审计、反向链接及基于真实 GSC/GA4/… | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/open-seo-mcp-claude-skills/) |
| [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog) | 3.3k | Claude Code 博客技能套件：30 子技能，5 个 agent，5-gate v1.9.0，支持谷歌排名和 AI 引用，持续开发中。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/claude-blog/) |
| [Illyism/seo-skills](https://github.com/Illyism/seo-skills) | 2.8k | Claude Code、Cursor 和 Codex 的 SEO skill：自动化、标题标签、博客更新、反向链接、客户旅程、视频转录和文案。 | [SAFE](https://agentskillshub.top/skill/Illyism/seo-skills/) |
| [leopard627/fire-your-seo-agency](https://github.com/leopard627/fire-your-seo-agency) | 1.1k | 自动审核优化SEO·AEO·GEO·LLMO·NEO的Claude Code技能，替代人工代理 | [SAFE](https://agentskillshub.top/skill/leopard627/fire-your-seo-agency/) |
| [AgriciDaniel/chatgpt-seo](https://github.com/AgriciDaniel/chatgpt-seo) | 982 | 将页面、草稿或 SEO 导出内容转为 ChatGPT 中的有来源修复计划。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/chatgpt-seo/) |
| [joeseesun/qiaomu-seo](https://github.com/joeseesun/qiaomu-seo) | 491 | 审计、诊断、研究、规划、实施、实验和验证网站在Google、Bing及AI搜索的SEO技术。 | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-seo/) |
| [inhouseseo/superseo-skills](https://github.com/inhouseseo/superseo-skills) | 458 | 11 个 SEO Claude skill：页面、链接、文章、E-E-A-T、语义差距审计；方法来自 Koray Tuğberk、Kyle Roof、Lily… | [SAFE](https://agentskillshub.top/skill/inhouseseo/superseo-skills/) |
| [ViryaZheng/recomby-geo](https://github.com/ViryaZheng/recomby-geo) | 434 | GEO 领域 AI 员工开源方案，包含 GEO Skills 包和精选 agent 及办公 CLI 列表。 | [SAFE](https://agentskillshub.top/skill/ViryaZheng/recomby-geo/) |
| [mars-tw/open-seo-advisor-skill](https://github.com/mars-tw/open-seo-advisor-skill) | 356 | 开源可携带的全域 SEO 顾问技能，支持多行业 SEO 检查修复与内容产出 | [SAFE](https://agentskillshub.top/skill/mars-tw/open-seo-advisor-skill/) |
| [akseolabs-seo/seo-coach](https://github.com/akseolabs-seo/seo-coach) | 338 | AK设计的免费开源AI SEO陪跑教练，适合SEO新手和小品牌网站 | [SAFE](https://agentskillshub.top/skill/akseolabs-seo/seo-coach/) |
| [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills) | 329 | Yan 的 agent skills 集合——Google Trends SEO 工作流、AI 新闻、autopilot 等，适用于 Claude Code… | [SAFE](https://agentskillshub.top/skill/yan-labs/yan-skills/) |
| [beyondtahir/beyondseo](https://github.com/beyondtahir/beyondseo) | 321 | 完整SEO工具：原生爬虫、SEO/AEO/GEO、内容、竞品和声誉，含206发布源和定制反链方案，无需API密钥。 | [SAFE](https://agentskillshub.top/skill/beyondtahir/beyondseo/) |
| [Ryze-AI-Adgent/seo-skills](https://github.com/Ryze-AI-Adgent/seo-skills) | 280 | 用于 Google Search Console 审计、流量下降、索引和关键词研究的 Claude skills，可选接入 Ryze AI。 | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/seo-skills/) |
| [aaron-he-zhu/seo-geo-claude-skills](https://github.com/aaron-he-zhu/seo-geo-claude-skills) | 273 | Signpost 包含16个SEO/GEO agent技能，aaron-marketing-skills仓库；本仓库保留20技能版本v9.9.12。安装：np… | [SAFE](https://agentskillshub.top/skill/aaron-he-zhu/seo-geo-claude-skills/) |
| [seranking/seo-skills](https://github.com/seranking/seo-skills) | 242 | Claude SEO Skills：用于 SE Ranking MCP server，涵盖内容简报、审计、关键词集群和 GEO。 | [SAFE](https://agentskillshub.top/skill/seranking/seo-skills/) |
| [Bomx/distribb-skill](https://github.com/Bomx/distribb-skill) | 218 | Distribb CLI、Claude、Codex、Hermes、OpenClaw 技能支持 AI 驱动的 SEO，使用 AI 写作并通过 Distribb… | [SAFE](https://agentskillshub.top/skill/Bomx/distribb-skill/) |
| [IamRamgarhia/All-In-One-Free-SEO-Tool](https://github.com/IamRamgarhia/All-In-One-Free-SEO-Tool) | 214 | 开源自托管 SEO 工具；99 项工具涵盖审计、排名、关键词、AI 搜索、内容、反链、本地 SEO、白标报告及修复 agent；无需付费 API，MIT。 | [SAFE](https://agentskillshub.top/skill/IamRamgarhia/All-In-One-Free-SEO-Tool/) |
| [zubair-trabzada/dataforseo-claude](https://github.com/zubair-trabzada/dataforseo-claude) | 190 | Claude Code 的 SEO 工具，基于 DataForSEO。13 个 skill、5 个 subagent，支持关键词、排名、反向链接、技术爬取、竞… | [SAFE](https://agentskillshub.top/skill/zubair-trabzada/dataforseo-claude/) |
| [yaojingang/GEOHub](https://github.com/yaojingang/GEOHub) | 176 | GEOHub：基于证据的GEO和SEO智能体技能，支持发现、诊断、内容、测量和SEO规划。 | [SAFE](https://agentskillshub.top/skill/yaojingang/GEOHub/) |
| [AgriciDaniel/seo-os](https://github.com/AgriciDaniel/seo-os) | 173 | SEO Office 是一个本地优先的 SEO 代理操作系统，包含 claw3d UI、claude-seo 专家和营销策略，作为私有仓库分发给非技术社区。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/seo-os/) |
| [garrettjsmith/localseoskills](https://github.com/garrettjsmith/localseoskills) | 170 | 开源 Claude 本地 SEO 工具，提供 skills、工具集成和自动化模板 | [SAFE](https://agentskillshub.top/skill/garrettjsmith/localseoskills/) |
| [zhtyyx/codex-seo](https://github.com/zhtyyx/codex-seo) | 165 | OpenAI Codex CLI开源免费SEO审计，移植claude-seo：26个skill、19类专职角色；技术SEO/schema/GEO/本地/电商 | [SAFE](https://agentskillshub.top/skill/zhtyyx/codex-seo/) |
| [deepakness/google-ai-search-optimization](https://github.com/deepakness/google-ai-search-optimization) | 148 | 基于 Google 搜索指导的非官方 Agent Skill，用于 AI 概览、AI 模式和 SEO 审计。 | [SAFE](https://agentskillshub.top/skill/deepakness/google-ai-search-optimization/) |
| [AKCodez/seo-god](https://github.com/AKCodez/seo-god) | 143 | 将 Claude Code 变成你网站的 SEO 代理，支持审计、测量、日常循环和定时运行，无需付费密钥。 | [SAFE](https://agentskillshub.top/skill/AKCodez/seo-god/) |
| [Houseofmvps/ultraship](https://github.com/Houseofmvps/ultraship) | 125 | ULTRASHIP Claude Code插件：39skill、33工具、11agent，涵盖安全、监控、SEO/AI检查和事件响应；1依赖、180测试、MIT | [SAFE](https://agentskillshub.top/skill/Houseofmvps/ultraship/) |
| [mykpono/ultimate-seo-geo](https://github.com/mykpono/ultimate-seo-geo) | 122 | Claude 的 SEO + GEO 技能，包含站点审核、AI 搜索优化、schema 生成、E-E-A-T 评估和诊断脚本，支持审核、规划和执行三种模式。 | [SAFE](https://agentskillshub.top/skill/mykpono/ultimate-seo-geo/) |
| [jdevalk/skills](https://github.com/jdevalk/skills) | 117 | Claude Code 的 GitHub 仓库和个人资料、WordPress 与 EmDash 插件、Astro SEO 及内容可读性 skills | [SAFE](https://agentskillshub.top/skill/jdevalk/skills/) |
| [huifer/claude-code-seo](https://github.com/huifer/claude-code-seo) | 111 | Next.js SEO 助手插件，自动化 SEO 审核，涵盖元数据、结构化数据、E-E-A-T、内容策略、本地 SEO 和外链建设，支持双语优化和智能路由检测。 | [SAFE](https://agentskillshub.top/skill/huifer/claude-code-seo/) |
| [KylonAI/self-driving-seo](https://github.com/KylonAI/self-driving-seo) | 107 | 开源 AI agent SEO 闭环：发现、起草、你发布、监测，打包为 Kylon、Claude Code 或 Codex 的 Skills、脚本与自动化模板。 | [SAFE](https://agentskillshub.top/skill/KylonAI/self-driving-seo/) |
| [TheMattBerman/seo-kit](https://github.com/TheMattBerman/seo-kit) | 103 | AI agent 识别关键词、撰写内容、监控排名并自我优化，包含两个 OpenClaw 技能形成复合 SEO 循环。 | [SAFE](https://agentskillshub.top/skill/TheMattBerman/seo-kit/) |
| [flaqai/Awesome_SEO_Writing_Skill](https://github.com/flaqai/Awesome_SEO_Writing_Skill) | 92 | 分享由Flaq AI团队开发的SEO写作技能合集 | [SAFE](https://agentskillshub.top/skill/flaqai/Awesome_SEO_Writing_Skill/) |
| [kirillgreen/seo-machine](https://github.com/kirillgreen/seo-machine) | 83 | 适用于 Claude Code 和 Codex 的 SEO skill：从产品资料到发布页面和每周运行 | [SAFE](https://agentskillshub.top/skill/kirillgreen/seo-machine/) |
| [nikhilbhansali/dataforseo-skill-claude](https://github.com/nikhilbhansali/dataforseo-skill-claude) | 70 | Claude Code 的 DataForSEO API 技能，完整的 SEO 数据集成 | [SAFE](https://agentskillshub.top/skill/nikhilbhansali/dataforseo-skill-claude/) |
| [agencia-conversion/agentic-seo-skills](https://github.com/agencia-conversion/agentic-seo-skills) | 64 | Claude Code 插件形式的 Agentic SEO 操作系统：项目 Wiki、DataForSEO 工作流、内容简报、技术 SEO 和人工审批关卡。 | [SAFE](https://agentskillshub.top/skill/agencia-conversion/agentic-seo-skills/) |
| [dannwaneri/seo-agent](https://github.com/dannwaneri/seo-agent) | 61 | 开源SEO审计代理，支持真实浏览器检测、反向链接评分和多引擎AI引用跟踪（Claude、ChatGPT等） | [SAFE](https://agentskillshub.top/skill/dannwaneri/seo-agent/) |
| [norahe0304-art/30x-seo](https://github.com/norahe0304-art/30x-seo) | 60 | 23个适用于Claude Code的生产级SEO技能，包括技术SEO、内容优化、关键词研究、反向链接分析和AI可见性监控。 | [SAFE](https://agentskillshub.top/skill/norahe0304-art/30x-seo/) |
| [southwellmedia/seo-audit](https://github.com/southwellmedia/seo-audit) | 59 | Claude Skill 用于 SEO 审核和 PDF 导出 | [SAFE](https://agentskillshub.top/skill/southwellmedia/seo-audit/) |
| [199-biotechnologies/claude-skill-seo-geo-optimizer](https://github.com/199-biotechnologies/claude-skill-seo-geo-optimizer) | 56 | 适用于SEO/GEO优化的Claude skill，支持内容分析、实体提取、schema生成和多格式审计报告。 | [SAFE](https://agentskillshub.top/skill/199-biotechnologies/claude-skill-seo-geo-optimizer/) |
| [XuanRanL/loamwright-SEO-Skill](https://github.com/XuanRanL/loamwright-SEO-Skill) | 55 | 面向Claude Code的生产级SEO和地理内容工厂，支持研究、写作、校对、优化、发布和监控。 | [SAFE](https://agentskillshub.top/skill/XuanRanL/loamwright-SEO-Skill/) |
| [RomeoSEO/seo-skills](https://github.com/RomeoSEO/seo-skills) | 54 | 48 个 SEO、AEO、LLM SEO、GEO 和 parasite SEO skill，适用于 Claude Code、Codex 和 AI agent。… | [SAFE](https://agentskillshub.top/skill/RomeoSEO/seo-skills/) |
| [mangollc/claude-seo-skill](https://github.com/mangollc/claude-seo-skill) | 48 | 面向机构的Claude Code SEO与AEO插件，支持关键词研究、技术审计、内容优化、本地SEO、外链和AI搜索优化。 | [SAFE](https://agentskillshub.top/skill/mangollc/claude-seo-skill/) |
| [tipsai/product-seo](https://github.com/tipsai/product-seo) | 44 | Claude Code 和 Codex 的 SEO skill：用自己的 Search Console 数据从搜索获取更多注册，基于实际工作而非清单。 | [SAFE](https://agentskillshub.top/skill/tipsai/product-seo/) |
| [deeployCO/youtube-seo-skills](https://github.com/deeployCO/youtube-seo-skills) | 40 | Claude Code 的高级 YouTube SEO 技能套件，含审计、优化、关键词、缩略图和竞品分析脚本。 | [SAFE](https://agentskillshub.top/skill/deeployCO/youtube-seo-skills/) |
| [sergekostenchuk/seo-llm-skill-cluster](https://github.com/sergekostenchuk/seo-llm-skill-cluster) | 40 | 基于任务计划的SEO和LLM友好型网站技能集群 | [SAFE](https://agentskillshub.top/skill/sergekostenchuk/seo-llm-skill-cluster/) |
| [NicoSKOOL/the-four-systems](https://github.com/NicoSKOOL/the-four-systems) | 39 | 四个由 Claude Code 触发的 SEO 技能，共享仪表盘更新，支持定时自动运行。 | [SAFE](https://agentskillshub.top/skill/NicoSKOOL/the-four-systems/) |
| [lhitches/claude-seo-skills](https://github.com/lhitches/claude-seo-skills) | 34 | 29个免费Claude Skills用于SEO和AI搜索，适用于Claude Desktop。 | [SAFE](https://agentskillshub.top/skill/lhitches/claude-seo-skills/) |
| [onlineopti/seo-skills-ai](https://github.com/onlineopti/seo-skills-ai) | 34 | AI SEO Agent优化套件，支持Claude Code、Antigravity、Cursor、Windsurf、Copilot、ChatGPT、Cline | [SAFE](https://agentskillshub.top/skill/onlineopti/seo-skills-ai/) |
| [rankmyseo/skills](https://github.com/rankmyseo/skills) | 30 | 用于 SEO 的 agent skill：借助 RankMySEO、Search Console 和 GA4 规划、构建、发布和维护网站。草稿。 | [SAFE](https://agentskillshub.top/skill/rankmyseo/skills/) |
| [MariusYvard/NullToHero](https://github.com/MariusYvard/NullToHero) | 29 | 适用于Claude Code、Codex、Kimi和Hermes的便携式Agent技能工具包，包含网页设计、SEO/GEO、审计和确定性移动验证。 | [SAFE](https://agentskillshub.top/skill/MariusYvard/NullToHero/) |
| [NicoSKOOL/rea-seo](https://github.com/NicoSKOOL/rea-seo) | 29 | AI Ranking的Claude skill，用DataForSEO分析网站排名落后原因：查5-10个关键词和3个对手，对比并制定计划，受REA启发且无关联。 | [SAFE](https://agentskillshub.top/skill/NicoSKOOL/rea-seo/) |
| [ziniman/ai-instruct](https://github.com/ziniman/ai-instruct) | 29 | 将 AI 助手转为高级网页开发者，提供 SEO、性能和 agent 准备指南，适用于 Claude Code、Cursor、Copilot 和 Windsur… | [SAFE](https://agentskillshub.top/skill/ziniman/ai-instruct/) |
| [bonnie-ship-it/AgriciDaniel-claude-seo](https://github.com/bonnie-ship-it/AgriciDaniel-claude-seo) | 28 | Claude SEO 是 Claude Code 的综合 SEO 分析技能，涵盖技术 SEO、页面分析、内容质量、结构化数据、图片优化、网站地图架构、AI 搜… | [CAUTION](https://agentskillshub.top/skill/bonnie-ship-it/AgriciDaniel-claude-seo/) |
| [thebigasif/google-leak-patents-seo](https://github.com/thebigasif/google-leak-patents-seo) | 27 | 2024年Google内容仓库API泄露，关联5456个搜索专利，包含848个排名信号和77663条专利权利要求，12阶段流程和26个决策手册，可作为Clau… | [SAFE](https://agentskillshub.top/skill/thebigasif/google-leak-patents-seo/) |
| [calm-north/seojuice-skills](https://github.com/calm-north/seojuice-skills) | 24 | 在 Claude、Codex 等中运行的深度 SEO 技能 | [SAFE](https://agentskillshub.top/skill/calm-north/seojuice-skills/) |
| [searchfit/searchfit-seo](https://github.com/searchfit/searchfit-seo) | 24 | 基于AI的Claude Code SEO工具，网站审计、内容规划、页面优化和可见性跟踪 | [SAFE](https://agentskillshub.top/skill/searchfit/searchfit-seo/) |
| [lionkiii/claude-seo-skills](https://github.com/lionkiii/claude-seo-skills) | 23 | 42条Claude Code SEO命令，涵盖站点审计、Ahrefs反链、GSC分析、SERP研究、内容概要、技术SEO和schema验证等 | [SAFE](https://agentskillshub.top/skill/lionkiii/claude-seo-skills/) |
| [marcotmguerra/seo-br-skill](https://github.com/marcotmguerra/seo-br-skill) | 16 | 面向巴西网站的 SEO skill：审计、关键词、本地 SEO、schema、pt-BR 文本及 AI 搜索 | [SAFE](https://agentskillshub.top/skill/marcotmguerra/seo-br-skill/) |
| [oegeyilmaz9/seo-aeo-geo-ultimate](https://github.com/oegeyilmaz9/seo-aeo-geo-ultimate) | 16 | 以证据为先的 SEO、AEO、GEO 和 AI 搜索工作流，适用于 Codex 和 Claude Code，一个路由器，27 个 skill。 | [SAFE](https://agentskillshub.top/skill/oegeyilmaz9/seo-aeo-geo-ultimate/) |
| [caifangwen/snakelens](https://github.com/caifangwen/snakelens) | 14 | SnakeLens 网站分析工具，Windows SEO 爬虫、CLI 与 MCP，Frida | [SAFE](https://agentskillshub.top/skill/caifangwen/snakelens/) |
| [spcaeo/growth-ops-kit](https://github.com/spcaeo/growth-ops-kit) | 14 | 适用于任何网站的开源增长指南与工具包：含工作顺序、页面检查规则、实战手册、课程与页面追踪器，专为 AI 编程 agent（Claude Code）打造。 | [SAFE](https://agentskillshub.top/skill/spcaeo/growth-ops-kit/) |
| [jrr996shujin-png/openclaw-seo-aeo-skills](https://github.com/jrr996shujin-png/openclaw-seo-aeo-skills) | 13 | OpenClaw 的 SEO 和 AEO 技能包，诊断网站健康，挖掘长尾问题，跟踪关键词排名和竞品内容，生成月度报告。 | [SAFE](https://agentskillshub.top/skill/jrr996shujin-png/openclaw-seo-aeo-skills/) |
| [lynnzc/loki-yan-seo-skill](https://github.com/lynnzc/loki-yan-seo-skill) | 13 | Loki Yan (@loki_yan_seo) 公开推文的非官方 Agent Skill，谷歌 SEO/AIO/GEO 诊断引擎。 | [SAFE](https://agentskillshub.top/skill/lynnzc/loki-yan-seo-skill/) |
| [NicoSKOOL/ai-ranking-scroll-seo](https://github.com/NicoSKOOL/ai-ranking-scroll-seo) | 12 | Claude Code skill：兼顾搜索排名的滚动驱动网站，使用 WebP、Schema、关键词匹配的 H1、Lighthouse 和 agentic b… | [SAFE](https://agentskillshub.top/skill/NicoSKOOL/ai-ranking-scroll-seo/) |
| [frankchiu-dev/proof-first-seo](https://github.com/frankchiu-dev/proof-first-seo) | 12 | 白话文商学院的10组SEO Agent Skills与52项可验算检测，有数据就验证，缺则说明并继续，支持Codex、Claude Code与离线CSV练习。 | [SAFE](https://agentskillshub.top/skill/frankchiu-dev/proof-first-seo/) |
| [ApollosWave/gsc-cli](https://github.com/ApollosWave/gsc-cli) | 11 | Google Search Console 官方技术 SEO 引擎，用纯 Ruby、零依赖自动化 Googlebot 索引、审计 Core Web Vital… | [SAFE](https://agentskillshub.top/skill/ApollosWave/gsc-cli/) |
| [IncomeStreamSurfer/seo-night-skill](https://github.com/IncomeStreamSurfer/seo-night-skill) | 11 | 修复 AI-slop SEO 的 Claude Code / OpenCode skill：每次更改一条命令、一个提交 | [SAFE](https://agentskillshub.top/skill/IncomeStreamSurfer/seo-night-skill/) |
| [kabde/seo-skills](https://github.com/kabde/seo-skills) | 11 | SEO Blogger Toolkit for Claude Code 包含15个WordPress技能：审计、写作、发布、主题集群、E-E-A-T、sche… | [SAFE](https://agentskillshub.top/skill/kabde/seo-skills/) |
| [s87343472/one-page-one-keyword](https://github.com/s87343472/one-page-one-keyword) | 11 | Claude 的 SEO 关键词布局优化技能 | [SAFE](https://agentskillshub.top/skill/s87343472/one-page-one-keyword/) |
| [saadsalmankhan/entity-seo-skill](https://github.com/saadsalmankhan/entity-seo-skill) | 11 | 为个人或品牌名排名第一的 Claude skill 和操作手册，包含站内 SEO、JSON-LD 实体图、站外权威及免费 GSC 排名自动化，MIT 许可。 | [SAFE](https://agentskillshub.top/skill/saadsalmankhan/entity-seo-skill/) |
| [devkindhq/github-seo-skill](https://github.com/devkindhq/github-seo-skill) | 10 | 用于 GitHub SEO 的 Agent Skill：仓库审计、面向搜索的 README、发布前扫描与 MCP 注册表收录。 | [SAFE](https://agentskillshub.top/skill/devkindhq/github-seo-skill/) |
| [freyships/directory-seo-audits](https://github.com/freyships/directory-seo-audits) | 10 | 目录网站的 8 项 SEO 审计，涵盖从创意到上线后，适用于 Letaido、Claude Code 和任何 agent 的 skill，使用 Ahrefs。 | [SAFE](https://agentskillshub.top/skill/freyships/directory-seo-audits/) |
| [nexscope-ai/ecommerce-seo-geo-skills](https://github.com/nexscope-ai/ecommerce-seo-geo-skills) | 9 | 电商SEO、地理定位、结构化数据、产品列表优化、关键词差距和买家意图内容的通用技能。 | [SAFE](https://agentskillshub.top/skill/nexscope-ai/ecommerce-seo-geo-skills/) |
| [ouranos-labs/pseolint](https://github.com/ouranos-labs/pseolint) | 9 | 发布前防护pSEO垃圾邮件，审计页面关系，AI筛查，支持8个LLM，含本地遥测和成本限制，MCP服务器。 | [SAFE](https://agentskillshub.top/skill/ouranos-labs/pseolint/) |
| [sayiyla/sayiyla-seo-ajan](https://github.com/sayiyla/sayiyla-seo-ajan) | 9 | 土耳其语优先的 SEO、AEO 和 GEO agent：网页校对、描述撰写、网站审计。Claude Code 插件及独立 Node 工具。MIT。 | [SAFE](https://agentskillshub.top/skill/sayiyla/sayiyla-seo-ajan/) |
| [email-marketing-skills-hub/seo-geo-aeo-optimizer-skills](https://github.com/email-marketing-skills-hub/seo-geo-aeo-optimizer-skills) | 8 | 19 个 Agent Skill，用于技术 SEO、GEO、AEO、AI 搜索适配、外链、内链及内容规划，将更多自然流量转化为销售线索与收入。 | [SAFE](https://agentskillshub.top/skill/email-marketing-skills-hub/seo-geo-aeo-optimizer-skills/) |
| [kevinwowo/waimao-seo-audit](https://github.com/kevinwowo/waimao-seo-audit) | 8 | 外贸独立站 SEO 审计，含整站审计、关键词聚类、Fan-Out 覆盖度和白标 HTML 报告及 Excel，支持 Claude Code 插件。 | [SAFE](https://agentskillshub.top/skill/kevinwowo/waimao-seo-audit/) |
| [sunlin-xiaonai/web-cafe-seo-agent-skill](https://github.com/sunlin-xiaonai/web-cafe-seo-agent-skill) | 8 | 使用 Codex 的 Web.Cafe SEO Agent，支持隐藏浏览器执行和聊天内结果。 | [SAFE](https://agentskillshub.top/skill/sunlin-xiaonai/web-cafe-seo-agent-skill/) |
| [venomous2/opencode-seo](https://github.com/venomous2/opencode-seo) | 8 | OpenCode 的 AI 原生 SEO 平台，包含规则引擎、SEO 代码检查、修复引擎、引用评分、漂移监控和图表报告。 | [SAFE](https://agentskillshub.top/skill/venomous2/opencode-seo/) |
| [DevBruceWayne/geo-check](https://github.com/DevBruceWayne/geo-check) | 7 | 零依赖SEO/GEO/AI曝光系统，含pSEO、全域矩阵、7平台地图、爬虫、schema、博客外链、MCP、Local Studio及9个agent skill | [SAFE](https://agentskillshub.top/skill/DevBruceWayne/geo-check/) |
| [WordRocket/claude-seo-skills](https://github.com/WordRocket/claude-seo-skills) | 7 | Claude 的 9 个免费 SEO skill：审计、本地 SEO 页面、AI Overviews 可见度、外链、恢复方案，用 WordRocket 发布 | [SAFE](https://agentskillshub.top/skill/WordRocket/claude-seo-skills/) |
| [affilino/ecommerce-seo-audit-skill](https://github.com/affilino/ecommerce-seo-audit-skill) | 7 | 电商SEO审计技能，提供产品页、分类页、技术SEO、日志分析和竞品调研等全面审计，支持Claude Code等AI编码助手。 | [SAFE](https://agentskillshub.top/skill/affilino/ecommerce-seo-audit-skill/) |
| [ifyour/gefei-seo-skill](https://github.com/ifyour/gefei-seo-skill) | 7 | 一个将 gefei 的 Google SEO 经验转化为 AI 知识库的 MCP skill，涵盖 KGR、站内/技术 SEO、外链建设、程序化 SEO 及… | [SAFE](https://agentskillshub.top/skill/ifyour/gefei-seo-skill/) |
| [rocketmandrey/seo-standup](https://github.com/rocketmandrey/seo-standup) | 7 | SEO skill：用于 AI agent，15 分钟站会，讲解如何根据现有需求设计网站。不使用付费 API。 | [SAFE](https://agentskillshub.top/skill/rocketmandrey/seo-standup/) |
| [shalintripathi/organic-os](https://github.com/shalintripathi/organic-os) | 7 | 使用 Claude 在自己网站上运行持续的 SEO/AEO 增长循环，提取 GA4 和 Search Console 数据，提出并应用经批准的修复，验证效果并… | [SAFE](https://agentskillshub.top/skill/shalintripathi/organic-os/) |
| [vamsireddy4/search-os](https://github.com/vamsireddy4/search-os) | 7 | Claude Code skill：SEO/AEO/GEO/AI可见性，覆盖Google、Bing、ChatGPT、Claude、Perplexity、AI… | [SAFE](https://agentskillshub.top/skill/vamsireddy4/search-os/) |
| [AndreasH96/seo-geo-consultant](https://github.com/AndreasH96/seo-geo-consultant) | 6 | Claude Code 插件：高级 SEO 和 GEO 顾问，负责技术 SEO、结构化数据和 AI 搜索可见性审核与实施。 | [SAFE](https://agentskillshub.top/skill/AndreasH96/seo-geo-consultant/) |
| [CrazySwami/wordpress-dev-skills](https://github.com/CrazySwami/wordpress-dev-skills) | 6 | Claude Code 的完整 WordPress 开发与自动化工具包，包含 Docker、Playground、白标、SEO、视觉质量检测和性能优化技能 | [SAFE](https://agentskillshub.top/skill/CrazySwami/wordpress-dev-skills/) |
| [oiov/overseas-web-seo](https://github.com/oiov/overseas-web-seo) | 6 | 出海 SEO/GEO skill：找词判词、新词站 SOP、养老站、AI 搜索、外链与流量诊断，用于 Claude Code、Codex 等 AI Agent | [SAFE](https://agentskillshub.top/skill/oiov/overseas-web-seo/) |
| [aakashmeena19/SEO-Boost](https://github.com/aakashmeena19/SEO-Boost) | 5 | Codex和Claude Code的SEO审计、关键词机会与优先改进，集成Google Search Console、GA4和PageSpeed。 | [SAFE](https://agentskillshub.top/skill/aakashmeena19/SEO-Boost/) |
| [cheng-sir-0038/seo-diagnosis-agent](https://github.com/cheng-sir-0038/seo-diagnosis-agent) | 5 | 具备只读工具循环和 Web 工作区的 SEO 诊断 agent | [SAFE](https://agentskillshub.top/skill/cheng-sir-0038/seo-diagnosis-agent/) |
| [owensky-dev/seo-gsc-ga4-analyst](https://github.com/owensky-dev/seo-gsc-ga4-analyst) | 5 | 使用 Google Search Console 和 GA4 数据进行本地 SEO 分析的 Codex skill | [SAFE](https://agentskillshub.top/skill/owensky-dev/seo-gsc-ga4-analyst/) |
| [skills-sh/claude-seo](https://github.com/skills-sh/claude-seo) | 5 | Claude Code 的 skill，含 13 个 SEO 命令——技术审计、内容和自动 agent | [SAFE](https://agentskillshub.top/skill/skills-sh/claude-seo/) |

<a id="type-audit"></a>
## 🩺 站点与页面审计

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-audit)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/wojcikdominik/openspider"><img src="assets/previews/wojcikdominik__openspider.jpg" width="260" alt="wojcikdominik/openspider"></a><br><sub><a href="https://github.com/wojcikdominik/openspider">wojcikdominik/openspider</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Ryze-AI-Adgent/technical-seo-claude-skills"><img src="assets/previews/Ryze-AI-Adgent__technical-seo-claude-skills.gif" width="260" alt="Ryze-AI-Adgent/technical-seo-claude-skills"></a><br><sub><a href="https://github.com/Ryze-AI-Adgent/technical-seo-claude-skills">Ryze-AI-Adgent/technical-seo-claude-skills</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp"><img src="assets/previews/eticastudio__technical-seo-audit-and-site-monitoring-mcp.jpg" width="260" alt="eticastudio/technical-seo-audit-and-site-monitoring-mcp"></a><br><sub><a href="https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp">eticastudio/technical-seo-audit-and-site-monitoring-mcp</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [seo-skills/seo-audit-skill](https://github.com/seo-skills/seo-audit-skill) | 1.3k | 命令行SEO审计工具，包含332条规则，涵盖20个类别，分析网站SEO、核心网页指标、安全头、结构化数据和无障碍等。 | [SAFE](https://agentskillshub.top/skill/seo-skills/seo-audit-skill/) |
| [Bhanunamikaze/Agentic-SEO-Skill](https://github.com/Bhanunamikaze/Agentic-SEO-Skill) | 1.2k | 面向Antigravity、Codex、Claude的LLM SEO分析技能，含16子技能、10专家agent和88辅助脚本。 | [SAFE](https://agentskillshub.top/skill/Bhanunamikaze/Agentic-SEO-Skill/) |
| [AgriciDaniel/jev-seo](https://github.com/AgriciDaniel/jev-seo) | 1.1k | 实时 SEO 审核任意网站，仅需一个首页 URL，由 Jev 评判。支持 PDF、XLSX 和 Markdown 报告。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/jev-seo/) |
| [tigerless-labs/seo-ops](https://github.com/tigerless-labs/seo-ops) | 992 | SEO基础检查Agent Skill：输入URL，获得爬虫视角的通过/失败报告，含证据，26项结构检查，无LLM，确定性。 | [SAFE](https://agentskillshub.top/skill/tigerless-labs/seo-ops/) |
| [JeffLi1993/seo-audit-skill](https://github.com/JeffLi1993/seo-audit-skill) | 799 | 适用于 OpenClaw、Claude Code 和 AI agents 的 SEO agent skill，生成初级 SEO 审核和高级技术 SEO 报告。 | [SAFE](https://agentskillshub.top/skill/JeffLi1993/seo-audit-skill/) |
| [iannuttall/seo](https://github.com/iannuttall/seo) | 707 | 通过本地CLI和MCP服务器，使用自有爬虫、Search Console和GA4数据提供70多种SEO审计工具。 | [SAFE](https://agentskillshub.top/skill/iannuttall/seo/) |
| [umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master) | 619 | Google SEO 完整文档，作为 AI 提示工具，映射路由、审核页面并逐步修复问题。 | [SAFE](https://agentskillshub.top/skill/umutxyp/Seo-Promt-Master/) |
| [SNLabat/SEO-GEO-AEO-Skill](https://github.com/SNLabat/SEO-GEO-AEO-Skill) | 375 | Claude 的 SEO/GEO/AEO 审计技能 | [SAFE](https://agentskillshub.top/skill/SNLabat/SEO-GEO-AEO-Skill/) |
| [squirrelscan/squirrelscan](https://github.com/squirrelscan/squirrelscan) | 364 | 针对编码 agent 的网站 QA 工具，涵盖 SEO、性能、安全、无障碍和 agent 体验的 300 多条审核规则 | [SAFE](https://agentskillshub.top/skill/squirrelscan/squirrelscan/) |
| [aleksandr-alhoff/seo-landing](https://github.com/aleksandr-alhoff/seo-landing) | 213 | 为 AI 编码 agent 提供高级技术 SEO 工程师能力，构建高性能技术优化的 SEO 着陆页，达到 100/100 Google PageSpeed 和… | [SAFE](https://agentskillshub.top/skill/aleksandr-alhoff/seo-landing/) |
| [spronta/crawlie](https://github.com/spronta/crawlie) | 142 | 快速免费开源技术SEO和地理爬虫，适用于人类和agent。 | [SAFE](https://agentskillshub.top/skill/spronta/crawlie/) |
| [squirrelscan/skills](https://github.com/squirrelscan/skills) | 119 | squirrelscan 的 Agent 技能，网站 QA 工具，包含 300 多条审计规则。 | [SAFE](https://agentskillshub.top/skill/squirrelscan/skills/) |
| [Snippet-Digital-Agency/tech-seo-audit-skill](https://github.com/Snippet-Digital-Agency/tech-seo-audit-skill) | 71 | Claude 的技术 SEO 审计技能 | [SAFE](https://agentskillshub.top/skill/Snippet-Digital-Agency/tech-seo-audit-skill/) |
| [wojcikdominik/openspider](https://github.com/wojcikdominik/openspider) | 67 | 开源网站爬虫与技术 SEO 审计工具，供 AI agents 和人类使用（macOS、Windows）。Rust + Tauri，原生支持 MCP。 | [SAFE](https://agentskillshub.top/skill/wojcikdominik/openspider/) |
| [sethblack/black-seo-analyzer](https://github.com/sethblack/black-seo-analyzer) | 62 | 技术 SEO 爬虫和网站审计工具，提供适用于 Claude、ChatGPT 及其他 AI 助手的 MCP 服务器。 | [SAFE](https://agentskillshub.top/skill/sethblack/black-seo-analyzer/) |
| [jakezward/seo-audit-skill](https://github.com/jakezward/seo-audit-skill) | 53 | 适用于 Claude、Codex 和 Cursor 的免费 SEO 审计 skill，含 480 项检查、排版报告、电子表格和修复提示词。 | [SAFE](https://agentskillshub.top/skill/jakezward/seo-audit-skill/) |
| [Ryze-AI-Adgent/technical-seo-claude-skills](https://github.com/Ryze-AI-Adgent/technical-seo-claude-skills) | 50 | 用于审计抓取结果、索引、内部链接和 Product schema 的 Claude skills，含本地示例。 | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/technical-seo-claude-skills/) |
| [eticastudio/technical-seo-audit-and-site-monitoring-mcp](https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp) | 49 | AI agents (Claude, ChatGPT) 用 SEO 审计与监控 MCP server，含死链、重定向分析及报告，开源 Screaming Fr… | [SAFE](https://agentskillshub.top/skill/eticastudio/technical-seo-audit-and-site-monitoring-mcp/) |
| [Horosheff/google-yandex-seo-skill](https://github.com/Horosheff/google-yandex-seo-skill) | 46 | 独立的 Cursor/OpenClaw SEO 审核技能，支持 Google 和 Yandex。 | [SAFE](https://agentskillshub.top/skill/Horosheff/google-yandex-seo-skill/) |
| [spruikco/fat-agent-skill](https://github.com/spruikco/fat-agent-skill) | 44 | FAT Agent 是一个 Claude Skill，自动化网站发布后的质量检测，涵盖 SEO、安全、无障碍和性能等。 | [SAFE](https://agentskillshub.top/skill/spruikco/fat-agent-skill/) |
| [AndacGuven/technical-seo-skill](https://github.com/AndacGuven/technical-seo-skill) | 35 | 这是一个面向生产的技术SEO审计技能，模拟真实技术SEO专家，发现网站可索引和不可索引的URL。 | [SAFE](https://agentskillshub.top/skill/AndacGuven/technical-seo-skill/) |
| [iamjeeth/launch-seo-skill](https://github.com/iamjeeth/launch-seo-skill) | 33 | Claude skill：网站上线后立即做的10项SEO工作 | [SAFE](https://agentskillshub.top/skill/iamjeeth/launch-seo-skill/) |
| [wonfull888/seo-audit](https://github.com/wonfull888/seo-audit) | 30 | SEO Audit Skill 是基于谷歌搜索指南和 Ahrefs SEO 清单的 AI SEO 审计工具，支持 92 项检查，结果与付费工具相当，适用于任何… | [SAFE](https://agentskillshub.top/skill/wonfull888/seo-audit/) |
| [iklynow-hue/seo-geo-skills](https://github.com/iklynow-hue/seo-geo-skills) | 28 | 适用于 Codex 和 Claude Code 的 SEO/GEO 站点审计技能，支持限量爬取、模板感知采样和本地 Lighthouse 或 PageSpee… | [SAFE](https://agentskillshub.top/skill/iklynow-hue/seo-geo-skills/) |
| [annygabb/pagespeed-seo-optimizer](https://github.com/annygabb/pagespeed-seo-optimizer) | 22 | 用于优化网站性能、SEO、无障碍和最佳实践的 Skill，基于 PageSpeed Insights 和 Lighthouse。 | [SAFE](https://agentskillshub.top/skill/annygabb/pagespeed-seo-optimizer/) |
| [erick-bergamini/Shopify-Theme-Audit-Skill](https://github.com/erick-bergamini/Shopify-Theme-Audit-Skill) | 16 | Claude Code skill，90 秒审计 Shopify 主题性能、SEO、AEO 和 GEO，含 80+ 检查、评分报告与 Liquid 修复。 | [SAFE](https://agentskillshub.top/skill/erick-bergamini/Shopify-Theme-Audit-Skill/) |
| [sodam-ai/SoDam-SeoMedic](https://github.com/sodam-ai/SoDam-SeoMedic) | 16 | Claude Code 插件，网站SEO/GEO诊断及GSC/GA4/PSI联动，Next.js项目自动修正和GitHub PR建议 | [SAFE](https://agentskillshub.top/skill/sodam-ai/SoDam-SeoMedic/) |
| [lucasm/skills](https://github.com/lucasm/skills) | 15 | 免费的 AI skills，用于审计 Web 应用的 AI 就绪度、SEO、性能、安全性和无障碍性等。 | [SAFE](https://agentskillshub.top/skill/lucasm/skills/) |
| [abhijeeth12/igotchu](https://github.com/abhijeeth12/igotchu) | 14 | 基于证据的 AI 编程 skill 与 CLI，用于安全、技术 SEO/GEO 审计及生产就绪检查，支持 Claude Code、Cursor、Codex 等 | [SAFE](https://agentskillshub.top/skill/abhijeeth12/igotchu/) |
| [spcaeo/toadstone](https://github.com/spcaeo/toadstone) | 12 | Screaming Frog 自托管替代方案：无按 URL 计费，含 222 项 SEO 检查，支持 JS 渲染、axe-core、HTTP API、MCP… | [SAFE](https://agentskillshub.top/skill/spcaeo/toadstone/) |
| [wishfy-ai/google-seo-geo-aeo-audit-skill](https://github.com/wishfy-ai/google-seo-geo-aeo-audit-skill) | 11 | 审计网站，检查谷歌推荐的所有AI搜索SEO、GEO、AEO最佳实践。 | [SAFE](https://agentskillshub.top/skill/wishfy-ai/google-seo-geo-aeo-audit-skill/) |
| [mario-hernandez/crawlforge](https://github.com/mario-hernandez/crawlforge) | 10 | 开源替代 Screaming Frog SEO Spider，包含 LLM 原生、MCP 服务器、269 条规则、DuckDB+Parquet 存储，MIT… | [SAFE](https://agentskillshub.top/skill/mario-hernandez/crawlforge/) |
| [Haniubub/seo-toolkit](https://github.com/Haniubub/seo-toolkit) | 9 | DeepSeek Harness的SEO审计工具包，本地运行，无需Claude Code和API密钥，包含53个Python脚本、24个子技能和18个agen… | [SAFE](https://agentskillshub.top/skill/Haniubub/seo-toolkit/) |
| [thebeastco/seobeast-audit](https://github.com/thebeastco/seobeast-audit) | 9 | 全站 SEO 审计：140+ 条规则，20 个类别。Claude Code skill 与 npm 库。 | [SAFE](https://agentskillshub.top/skill/thebeastco/seobeast-audit/) |
| [zaynstackdev/seo-crew](https://github.com/zaynstackdev/seo-crew) | 9 | 120 个 AI subagent 在你的电脑上以摇摆的 3D 徽章形式逐一检查网站的 SEO、内容、方案和发布，使用你自己的 Claude Code。 | [SAFE](https://agentskillshub.top/skill/zaynstackdev/seo-crew/) |
| [JittoJoseph/seo-skills](https://github.com/JittoJoseph/seo-skills) | 8 | 面向 Claude Code、Codex 和 Cursor 的 Shopify SEO 审计工具，通过 URL 检查爬虫可读内容及优先修复项，无需应用或 AP… | [SAFE](https://agentskillshub.top/skill/JittoJoseph/seo-skills/) |
| [mikiarlo3/enso-SEO-GEO](https://github.com/mikiarlo3/enso-SEO-GEO) | 8 | 用于SEO/GEO审计的新Claude技能 | [SAFE](https://agentskillshub.top/skill/mikiarlo3/enso-SEO-GEO/) |
| [Mehmoodqureshi/seo-tools-mcp](https://github.com/Mehmoodqureshi/seo-tools-mcp) | 6 | SEO 工具包（MCP server）：免密钥提供页面审计、robots.txt、站点地图、结构化数据、坏链检查和 PageSpeed 分析 | [SAFE](https://agentskillshub.top/skill/Mehmoodqureshi/seo-tools-mcp/) |
| [Shantodotdev/blacksparrow](https://github.com/Shantodotdev/blacksparrow) | 6 | 本地优先的高速网站爬虫和120条规则的技术SEO审核引擎，支持原生MCP。 | [SAFE](https://agentskillshub.top/skill/Shantodotdev/blacksparrow/) |
| [ducrz/seo-audit-marketplace](https://github.com/ducrz/seo-audit-marketplace) | 6 | 基于Google和Bing标准的SEO审计评分插件，适用于Claude Code | [SAFE](https://agentskillshub.top/skill/ducrz/seo-audit-marketplace/) |
| [omerbatutandogan/seekwide](https://github.com/omerbatutandogan/seekwide) | 6 | Claude Code 站点审计插件：脚本检查 SEO、Core Web Vitals、链接、被黑迹象与图片视频，可复跑，附证据、复现评分、交付报告及复审验证。 | [SAFE](https://agentskillshub.top/skill/omerbatutandogan/seekwide/) |
| [6t9xstar/one-step-seo](https://github.com/6t9xstar/one-step-seo) | 5 | 一条命令完成 SEO 与 GEO 审计，提供评分和可执行修复建议。零依赖 Node.js CLI + AI skill。 | [SAFE](https://agentskillshub.top/skill/6t9xstar/one-step-seo/) |
| [ArgiSam/webSavior](https://github.com/ArgiSam/webSavior) | 5 | 面向 Codex 和 Claude Code 的开源网站审计与网页设计 skill，含 38 项核心与 20 项技术栈安全检查，审查无障碍、SEO 及上线就绪… | [SAFE](https://agentskillshub.top/skill/ArgiSam/webSavior/) |
| [Luzikov/codex-seo-skill](https://github.com/Luzikov/codex-seo-skill) | 5 | Codex 的 SEO 审计技能，包含技术 SEO、schema、AI 搜索和 Next.js 代码审查。 | [SAFE](https://agentskillshub.top/skill/Luzikov/codex-seo-skill/) |
| [autominhlinh/web-growth-guard](https://github.com/autominhlinh/web-growth-guard) | 5 | 面向 Web 开发者和 MCP agent 的只读 SEO 回归门控、AI 搜索发现与增长分析。MIT，Python，零运行时依赖。 | [SAFE](https://agentskillshub.top/skill/autominhlinh/web-growth-guard/) |
| [cihantopac/searvex](https://github.com/cihantopac/searvex) | 5 | 开源网站与仓库 SEO/GEO 审计工具：根因分组、编码 agent 修复提示及可回滚的安全代码修复，提供 CLI 和 Claude Code 插件。 | [SAFE](https://agentskillshub.top/skill/cihantopac/searvex/) |
| [jgoullet/seo-geo-audit](https://github.com/jgoullet/seo-geo-audit) | 5 | Claude Code/Claude.ai 的 SEO-GEO 系统：5 个 skill，涵盖技术SEO、AI可见性和竞品分析，默认英文 | [SAFE](https://agentskillshub.top/skill/jgoullet/seo-geo-audit/) |
| [vdalhambra/siteaudit-mcp](https://github.com/vdalhambra/siteaudit-mcp) | 5 | 针对任意网址的即时SEO、性能和安全审计，AI代理的MCP服务器 | [SAFE](https://agentskillshub.top/skill/vdalhambra/siteaudit-mcp/) |

<a id="type-research"></a>
## 🔎 关键词与排名研究

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-research)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/meka-im/google-trends-for-agent"><img src="assets/previews/meka-im__google-trends-for-agent.jpg" width="260" alt="meka-im/google-trends-for-agent"></a><br><sub><a href="https://github.com/meka-im/google-trends-for-agent">meka-im/google-trends-for-agent</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/avalonreset/legends-geogrid"><img src="assets/previews/avalonreset__legends-geogrid.jpg" width="260" alt="avalonreset/legends-geogrid"></a><br><sub><a href="https://github.com/avalonreset/legends-geogrid">avalonreset/legends-geogrid</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Ryze-AI-Adgent/ahrefs-claude-skills"><img src="assets/previews/Ryze-AI-Adgent__ahrefs-claude-skills.gif" width="260" alt="Ryze-AI-Adgent/ahrefs-claude-skills"></a><br><sub><a href="https://github.com/Ryze-AI-Adgent/ahrefs-claude-skills">Ryze-AI-Adgent/ahrefs-claude-skills</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [zhuyansen/new-term-radar](https://github.com/zhuyansen/new-term-radar) | 2.3k | 每日追踪新AI术语：新模型、产品和仓库名称，来自X、Hugging Face、GitHub和网站地图。 | [SAFE](https://agentskillshub.top/skill/zhuyansen/new-term-radar/) |
| [meka-im/google-trends-for-agent](https://github.com/meka-im/google-trends-for-agent) | 1.1k | 开源 (MIT) pytrends 替代方案，适用于 AI agents、CLI 和 MCP，通过 59 个 Google Ads 锚点校准每日搜索量 | [SAFE](https://agentskillshub.top/skill/meka-im/google-trends-for-agent/) |
| [ogentoai/bloodseo](https://github.com/ogentoai/bloodseo) | 185 | Semrush 和 Ahrefs 的开源替代品：单个程序，3 MB 下载，供你和你的 AI agent 使用。OpenSEO，用 Blood 重构。 | [SAFE](https://agentskillshub.top/skill/ogentoai/bloodseo/) |
| [AgriciDaniel/Keywordo-kun-AI-SEO-Agent-n8n-Workflow](https://github.com/AgriciDaniel/Keywordo-kun-AI-SEO-Agent-n8n-Workflow) | 89 | 该工作流使用 n8n、Gemini 和 DataForSEO 创建 AI 代理，监控竞争对手，发现关键词空缺，自动写博客。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/Keywordo-kun-AI-SEO-Agent-n8n-Workflow/) |
| [avalonreset/legends-geogrid](https://github.com/avalonreset/legends-geogrid) | 78 | 开源 Google 地图排名检查器：商家 SEO 研究、关键词分析、街道地图和可执行报告，成本与 DataForSEO 相当。 | [SAFE](https://agentskillshub.top/skill/avalonreset/legends-geogrid/) |
| [Ryze-AI-Adgent/ahrefs-claude-skills](https://github.com/Ryze-AI-Adgent/ahrefs-claude-skills) | 47 | Ryze AI 开发的 Ahrefs Claude skills，基于 CSV 导出数据实现内容缺口、关键词筛选、外链和流量衰减分析。 | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/ahrefs-claude-skills/) |
| [AgriciDaniel/dataforseo-agent](https://github.com/AgriciDaniel/dataforseo-agent) | 43 | 用通俗语言提问 SEO，终端查看 DataForSEO 图表、表格和地图，付费前先看价格。 | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/dataforseo-agent/) |
| [Bomx/seo-keyword-research](https://github.com/Bomx/seo-keyword-research) | 22 | 使用 Claude Code 等代理系统的 SEO 关键词研究 AI 代理，包含三种方法。 | [SAFE](https://agentskillshub.top/skill/Bomx/seo-keyword-research/) |
| [JohnWayneeee/free-seo-mcp](https://github.com/JohnWayneeee/free-seo-mcp) | 14 | 面向 Claude 和 Cursor 的免费关键词研究 MCP 服务器，可获取自动补全、Google Trends、Bing 搜索量、Reddit 讨论串和竞… | [SAFE](https://agentskillshub.top/skill/JohnWayneeee/free-seo-mcp/) |
| [getcheapapi/getcheapapi](https://github.com/getcheapapi/getcheapapi) | 13 | 开源的付费数据和媒体 API 价格路由器：为每次调用选择最低价提供商，为 AI agent 提供预算控制 | [SAFE](https://agentskillshub.top/skill/getcheapapi/getcheapapi/) |
| [hithereiamaliff/mcp-keywords-everywhere](https://github.com/hithereiamaliff/mcp-keywords-everywhere) | 12 | MCP 服务器，提供 Keywords Everywhere API 以进行 SEO 研究和关键词分析。 | [SAFE](https://agentskillshub.top/skill/hithereiamaliff/mcp-keywords-everywhere/) |
| [seoutilsapp/seo-utils-skills](https://github.com/seoutilsapp/seo-utils-skills) | 12 | SEO Utils MCP 服务器的自定义技能，帮助 AI 助手选择合适工具 | [SAFE](https://agentskillshub.top/skill/seoutilsapp/seo-utils-skills/) |
| [avalonreset/legends-dataforseo](https://github.com/avalonreset/legends-dataforseo) | 9 | DataForSEO Python 客户端/CLI：Google SERP、Maps、Business Profile 查询、关键词量研究和证据保存。 | [SAFE](https://agentskillshub.top/skill/avalonreset/legends-dataforseo/) |
| [HasData/google-trends-mcp](https://github.com/HasData/google-trends-mcp) | 7 | HasData 提供的 Google Trends MCP 服务器，包含时间、地区兴趣及相关查询和主题的 JSON 数据。 | [SAFE](https://agentskillshub.top/skill/HasData/google-trends-mcp/) |
| [maciekpaszkiewicz/keyword-mapper](https://github.com/maciekpaszkiewicz/keyword-mapper) | 7 | Claude Code 的自主 SEO 关键词研究与 URL 映射代理，获取网站地图，查询 DataForSEO，防止关键词自相残杀。 | [SAFE](https://agentskillshub.top/skill/maciekpaszkiewicz/keyword-mapper/) |
| [GroMarketing/keyword-planner-mcp](https://github.com/GroMarketing/keyword-planner-mcp) | 6 | Google Keyword Planner MCP服务和CLI，AI agent免费关键词研究工具，含搜索量、24个月历史、同比、季节性、竞争及出价，只读。 | [SAFE](https://agentskillshub.top/skill/GroMarketing/keyword-planner-mcp/) |
| [SerpstatGlobal/serpstat-mcp-skills](https://github.com/SerpstatGlobal/serpstat-mcp-skills) | 6 | Serpstat MCP Skills for Claude 提供SEO报告、竞争差距分析和内容策略，快速见效。 | [SAFE](https://agentskillshub.top/skill/SerpstatGlobal/serpstat-mcp-skills/) |
| [catorch/dataforseo-api-cli](https://github.com/catorch/dataforseo-api-cli) | 5 | DataForSEO API 零依赖命令行工具。 | [SAFE](https://agentskillshub.top/skill/catorch/dataforseo-api-cli/) |
| [gbessoni/keyword-seo-agent](https://github.com/gbessoni/keyword-seo-agent) | 5 | 基于预估月收入的关键词研究，包含ORCAS CTR数据、意图转化率、AI可见性评分和本地长尾生成，支持Claude Code、OpenClaw、Codex技能… | [SAFE](https://agentskillshub.top/skill/gbessoni/keyword-seo-agent/) |

<a id="type-data_mcp"></a>
## 🔌 SEO 数据 MCP 与监控面板

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-data_mcp)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/abdelkareemkobo/seo_otter"><img src="assets/previews/abdelkareemkobo__seo_otter.jpg" width="260" alt="abdelkareemkobo/seo_otter"></a><br><sub><a href="https://github.com/abdelkareemkobo/seo_otter">abdelkareemkobo/seo_otter</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/LevapVeeskela/lv24-seo-optimizer"><img src="assets/previews/LevapVeeskela__lv24-seo-optimizer.jpg" width="260" alt="LevapVeeskela/lv24-seo-optimizer"></a><br><sub><a href="https://github.com/LevapVeeskela/lv24-seo-optimizer">LevapVeeskela/lv24-seo-optimizer</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [every-app/open-seo](https://github.com/every-app/open-seo) | 32.0k | Semrush 和 Ahrefs 的开源替代方案 | [SAFE](https://agentskillshub.top/skill/every-app/open-seo/) |
| [AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc) | 2.5k | 结合 Claude AI 的 Google Search Console Insights，助力 SEO 分析 | [SAFE](https://agentskillshub.top/skill/AminForou/mcp-gsc/) |
| [ankurmans/caldrin-search-oss](https://github.com/ankurmans/caldrin-search-oss) | 933 | 带有 MCP 服务器的 SEO 和 AI 可见性平台，支持使用自有服务商密钥在 Cloudflare 上自托管。 | [SAFE](https://agentskillshub.top/skill/ankurmans/caldrin-search-oss/) |
| [crawlseo/crawlseo](https://github.com/crawlseo/crawlseo) | 768 | 开源SEO监控，集成GSC、网站爬虫和核心网页指标于一体。 | [SAFE](https://agentskillshub.top/skill/crawlseo/crawlseo/) |
| [avansaber/seo-monster](https://github.com/avansaber/seo-monster) | 489 | SEOMonster：基于用户凭证的本地MCP服务器，支持Google Search Console、GA4、PageSpeed Insights和Cloud… | [SAFE](https://agentskillshub.top/skill/avansaber/seo-monster/) |
| [saurabhsharma2u/search-console-mcp](https://github.com/saurabhsharma2u/search-console-mcp) | 352 | 搜索与分析数据基础设施，支持Google Search Console、Bing Webmaster Tools、Google Adsense和GA4，适用于… | [SAFE](https://agentskillshub.top/skill/saurabhsharma2u/search-console-mcp/) |
| [ahonn/mcp-server-gsc](https://github.com/ahonn/mcp-server-gsc) | 299 | MCP 服务器，提供 Google Search Console 访问服务 | [SAFE](https://agentskillshub.top/skill/ahonn/mcp-server-gsc/) |
| [dataforseo/mcp-server-typescript](https://github.com/dataforseo/mcp-server-typescript) | 278 | DataForSEO API 的 modelcontextprotocol 服务器 | [SAFE](https://agentskillshub.top/skill/dataforseo/mcp-server-typescript/) |
| [cnych/seo-mcp](https://github.com/cnych/seo-mcp) | 259 | 基于Ahrefs数据的免费SEO工具MCP服务，包含反向链接和关键词建议等功能。 | [SAFE](https://agentskillshub.top/skill/cnych/seo-mcp/) |
| [Suganthan-Mohanadasan/Suganthans-GSC-MCP](https://github.com/Suganthan-Mohanadasan/Suganthans-GSC-MCP) | 215 | 一个用于Google Search Console的MCP服务器，提供29种工具分析搜索数据和指标。 | [SAFE](https://agentskillshub.top/skill/Suganthan-Mohanadasan/Suganthans-GSC-MCP/) |
| [egebese/dataseo-mcp](https://github.com/egebese/dataseo-mcp) | 195 | 基于MCP和Ahrefs数据的免费SEO研究工具，提供反向链接分析、关键词研究和流量估算。 | [SAFE](https://agentskillshub.top/skill/egebese/dataseo-mcp/) |
| [Shipper-dot-now/conqueror-seo](https://github.com/Shipper-dot-now/conqueror-seo) | 153 | 开源Ahrefs+Semrush、Profound+Peec AI，面向AI agent的SEO与AI引用工具，含MCP server、REST API与CLI | [SAFE](https://agentskillshub.top/skill/Shipper-dot-now/conqueror-seo/) |
| [houtini-ai/seo-audit](https://github.com/houtini-ai/seo-audit) | 117 | 免费SEO审计MCP服务器，整合Google Search Console、首方爬虫、DataForSEO和Majestic SEO数据，完成技术SEO审计。 | [SAFE](https://agentskillshub.top/skill/houtini-ai/seo-audit/) |
| [NeoZi12/dispatchseo](https://github.com/NeoZi12/dispatchseo) | 107 | 将 AI agent 用作 SEO 经理，支持 Claude Code、Codex 和 Cursor，开源替代 SEObot 和 Outrank | [SAFE](https://agentskillshub.top/skill/NeoZi12/dispatchseo/) |
| [bzsasson/screaming-frog-mcp](https://github.com/bzsasson/screaming-frog-mcp) | 102 | Screaming Frog SEO Spider 的无头 MCP 服务器，通过 CLI 运行爬取、导出和分析数据，适合定时审计和自动化任务。 | [SAFE](https://agentskillshub.top/skill/bzsasson/screaming-frog-mcp/) |
| [duckduckdeploy/openseo](https://github.com/duckduckdeploy/openseo) | 91 | 开源版 Ahrefs 和 SEMrush | [SAFE](https://agentskillshub.top/skill/duckduckdeploy/openseo/) |
| [Skobyn/dataforseo-mcp-server](https://github.com/Skobyn/dataforseo-mcp-server) | 83 | DataForSEO API 的全面 stdio MCP 服务器 | [SAFE](https://agentskillshub.top/skill/Skobyn/dataforseo-mcp-server/) |
| [seyka-ai/yandex-tools-mcp](https://github.com/seyka-ai/yandex-tools-mcp) | 77 | Yandex MCP：Search、Wordstat、Webmaster、Metrika、Direct；Claude 等工具支持俄/CIS 关键词/SEO/P… | [SAFE](https://agentskillshub.top/skill/seyka-ai/yandex-tools-mcp/) |
| [fenjo26/OpenGSC](https://github.com/fenjo26/OpenGSC) | 76 | 自托管Google Search Console仪表盘，支持排名跟踪、关键词研究、AI可见性审核和AI SEO内容套件，含94工具MCP服务器，无需订阅，使用… | [CAUTION](https://agentskillshub.top/skill/fenjo26/OpenGSC/) |
| [springvoiceswell/semrush-ai-tool](https://github.com/springvoiceswell/semrush-ai-tool) | 48 | Semrush SEO AI 分析工具 MCP 服务器和命令行，用于关键词研究、域名分析和反向链接分析 | [SAFE](https://agentskillshub.top/skill/springvoiceswell/semrush-ai-tool/) |
| [Suganthan-Mohanadasan/Suganthans-BigQuery-MCP-Server](https://github.com/Suganthan-Mohanadasan/Suganthans-BigQuery-MCP-Server) | 45 | Claude 的 BigQuery MCP 服务器，支持自然语言查询和内置 GSC 批量导出数据的 SEO 分析工具 | [SAFE](https://agentskillshub.top/skill/Suganthan-Mohanadasan/Suganthans-BigQuery-MCP-Server/) |
| [mrkooblu/semrush-mcp](https://github.com/mrkooblu/semrush-mcp) | 40 | MCP 服务器实现，提供访问 Semrush API 数据的工具。 | [SAFE](https://agentskillshub.top/skill/mrkooblu/semrush-mcp/) |
| [mshahiddigital/screamingfrog-audit-mcp](https://github.com/mshahiddigital/screamingfrog-audit-mcp) | 24 | 通过 Claude、Cursor 或任何 MCP 客户端驱动 Screaming Frog SEO Spider，实现无头爬取、问题排名、分析和报告分享，支持… | [SAFE](https://agentskillshub.top/skill/mshahiddigital/screamingfrog-audit-mcp/) |
| [AKzar1el/mcp-gsc](https://github.com/AKzar1el/mcp-gsc) | 19 | Google Search Console MCP 服务器，支持 Claude、Cursor、ChatGPT 等，查询点击、展示、排名、URL 检查、站点地图… | [SAFE](https://agentskillshub.top/skill/AKzar1el/mcp-gsc/) |
| [acamolese/google-search-console-mcp](https://github.com/acamolese/google-search-console-mcp) | 14 | MCP 服务器，提供17个只读工具，涵盖性能查询、快速优化、CTR差距、流量诊断和索引，含英文或意大利文白标SEO审计。 | [SAFE](https://agentskillshub.top/skill/acamolese/google-search-console-mcp/) |
| [Datafor-dev/datafor-mcp](https://github.com/Datafor-dev/datafor-mcp) | 13 | datafor.dev官方MCP服务，为AI agent返回干净网页数据：由已测代码提供固定JSON字段，适用于Claude、Cursor及任意MCP客户端。 | [SAFE](https://agentskillshub.top/skill/Datafor-dev/datafor-mcp/) |
| [harlan-zw/gscdump](https://github.com/harlan-zw/gscdump) | 13 | 导出完整 Google Search Console 数据集，利用 agents 发现洞见并优化 SEO。 | [SAFE](https://agentskillshub.top/skill/harlan-zw/gscdump/) |
| [itsjwill/seoctopus](https://github.com/itsjwill/seoctopus) | 13 | 8臂SEO智能，MCP服务器和CLI，含23个排名跟踪、分析和监控工具 | [SAFE](https://agentskillshub.top/skill/itsjwill/seoctopus/) |
| [abdelkareemkobo/seo_otter](https://github.com/abdelkareemkobo/seo_otter) | 11 | 免费开源 SEO 工具与本地 MCP 服务器，用于 Google Search Console、Bing、AI Overviews 和网站审计 | [SAFE](https://agentskillshub.top/skill/abdelkareemkobo/seo_otter/) |
| [benjaminard/s33k](https://github.com/benjaminard/s33k) | 8 | 基于MCP的开源自托管单用户SEO、AI搜索和分析套件，SerpBear分支。 | [SAFE](https://agentskillshub.top/skill/benjaminard/s33k/) |
| [sudomichael/search-console-mcp](https://github.com/sudomichael/search-console-mcp) | 8 | 适用于Claude、Cursor及MCP客户端的Google Search Console，一次登录，30秒设置，无需Google Cloud项目，只读权限。 | [SAFE](https://agentskillshub.top/skill/sudomichael/search-console-mcp/) |
| [zizzfizzix/mcp-server-bwt](https://github.com/zizzfizzix/mcp-server-bwt) | 8 | Bing Webmaster Tools 的 Model Context Protocol 服务器，支持 Claude.ai 等客户端访问 BWT API | [SAFE](https://agentskillshub.top/skill/zizzfizzix/mcp-server-bwt/) |
| [Skobyn/mcp-dataforseo](https://github.com/Skobyn/mcp-dataforseo) | 7 | DataForSEO API 的模型上下文协议服务器 | [SAFE](https://agentskillshub.top/skill/Skobyn/mcp-dataforseo/) |
| [lionkiii/google-searchconsole-mcp](https://github.com/lionkiii/google-searchconsole-mcp) | 7 | MCP 服务器用于 Google Search Console，查询搜索分析、检查 URL、查找关键词机会、跟踪 SEO 绩效，支持 Claude Deskt… | [SAFE](https://agentskillshub.top/skill/lionkiii/google-searchconsole-mcp/) |
| [theYahia/yandex-webmaster-mcp](https://github.com/theYahia/yandex-webmaster-mcp) | 7 | Yandex Webmaster 的 MCP 服务器，支持 SEO、索引和搜索查询，属于 WWmcp 的 114 个新兴市场 MCP 服务器之一。 | [SAFE](https://agentskillshub.top/skill/theYahia/yandex-webmaster-mcp/) |
| [LevapVeeskela/lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer) | 5 | 免费优先的人与AI agent SEO控制面：MCP/CLI/skill用GSC、Yandex、Bing/IndexNow、CrUX、PSI、抓取与定时邮件报告 | [SAFE](https://agentskillshub.top/skill/LevapVeeskela/lv24-seo-optimizer/) |
| [sonnivasquez/gsc-mcp](https://github.com/sonnivasquez/gsc-mcp) | 5 | 用于 SEO 分析的本地 Google Search Console MCP 服务器 | [CAUTION](https://agentskillshub.top/skill/sonnivasquez/gsc-mcp/) |

<a id="type-geo"></a>
## 🤖 GEO 与 AI 搜索可见性

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-geo)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/AlexjComeau/marmalade"><img src="assets/previews/AlexjComeau__marmalade.gif" width="260" alt="AlexjComeau/marmalade"></a><br><sub><a href="https://github.com/AlexjComeau/marmalade">AlexjComeau/marmalade</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/soyenriquerocha/claude-seo-ai"><img src="assets/previews/soyenriquerocha__claude-seo-ai.jpg" width="260" alt="soyenriquerocha/claude-seo-ai"></a><br><sub><a href="https://github.com/soyenriquerocha/claude-seo-ai">soyenriquerocha/claude-seo-ai</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/cooleryu/opengeo"><img src="assets/previews/cooleryu__opengeo.jpg" width="260" alt="cooleryu/opengeo"></a><br><sub><a href="https://github.com/cooleryu/opengeo">cooleryu/opengeo</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | 12.7k | Claude Code 的 GEO-first SEO 技能，提供网站搜索优化、评分、爬虫分析、品牌权威、结构化数据和报告。 | [SAFE](https://agentskillshub.top/skill/zubair-trabzada/geo-seo-claude/) |
| [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo) | 11.7k | 开源GEO/AI可见度CLI、TypeScript SDK、GitHub Action与B2B获客工具，支持ChatGPT、Perplexity等及亚洲AI | [SAFE](https://agentskillshub.top/skill/Albert-Weasker/niubigeo/) |
| [Auriti-Labs/geo-optimizer-skill](https://github.com/Auriti-Labs/geo-optimizer-skill) | 1.6k | 开源AEO和GEO工具包，审计优化并跟踪ChatGPT等AI是否引用你的网站，支持CLI、Python、MCP、Astro。 | [SAFE](https://agentskillshub.top/skill/Auriti-Labs/geo-optimizer-skill/) |
| [onvoyage-ai/gtm-engineer-skills](https://github.com/onvoyage-ai/gtm-engineer-skills) | 1.4k | 提升网站 AEO 和 GEO 评分的 Claude Code skill：16 项基础检查、6 个智能维度、框架适配修复 | [SAFE](https://agentskillshub.top/skill/onvoyage-ai/gtm-engineer-skills/) |
| [elmohq/elmo](https://github.com/elmohq/elmo) | 992 | 开源的AEO和GEO平台，跟踪ChatGPT等AI搜索中品牌提及和引用，MIT许可，自托管，指标可审计。 | [SAFE](https://agentskillshub.top/skill/elmohq/elmo/) |
| [yaojingang/yao-geo-skills](https://github.com/yaojingang/yao-geo-skills) | 971 | 一个持续更新的开源GEO内容和工作流Skill集合。 | [SAFE](https://agentskillshub.top/skill/yaojingang/yao-geo-skills/) |
| [Fangx-AI/geo-doctor](https://github.com/Fangx-AI/geo-doctor) | 502 | GEO医生：分析豆包、DeepSeek、ChatGPT、Claude未推荐原因，修改资料和内容并复查。开源中英双语GEO skill。 | [SAFE](https://agentskillshub.top/skill/Fangx-AI/geo-doctor/) |
| [limelit-co/open](https://github.com/limelit-co/open) | 442 | 自托管AI可见性追踪，监测ChatGPT、Claude等提及和引用品牌情况。 | [SAFE](https://agentskillshub.top/skill/limelit-co/open/) |
| [ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) | 404 | GetCito 开源的 AI 搜索优化、答案引擎优化和 AI 可见性跟踪工具。 | [SAFE](https://agentskillshub.top/skill/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool/) |
| [addyosmani/agentic-seo](https://github.com/addyosmani/agentic-seo) | 370 | 智能体 SEO / 智能体引擎优化（AEO）工具 | [SAFE](https://agentskillshub.top/skill/addyosmani/agentic-seo/) |
| [danishashko/geo-aeo-tracker](https://github.com/danishashko/geo-aeo-tracker) | 362 | 开源 AEO 工具，追踪 ChatGPT、Perplexity、Gemini、Google AI Mode 的品牌提及与引用；MCP+CLI，可自托管，MIT。 | [SAFE](https://agentskillshub.top/skill/danishashko/geo-aeo-tracker/) |
| [ALLENLION35/geo-first-principles](https://github.com/ALLENLION35/geo-first-principles) | 306 | 面向企业负责人的开源 GEO 分析 Skill，判断适合性、价值及投入，提供场景和行动建议，支持 Agent Skills 格式。 | [SAFE](https://agentskillshub.top/skill/ALLENLION35/geo-first-principles/) |
| [ansvisor/ansvisor](https://github.com/ansvisor/ansvisor) | 288 | 开源AI搜索智能平台，跟踪分析ChatGPT、Claude等AI的可见性、引用、提示和内容机会。 | [SAFE](https://agentskillshub.top/skill/ansvisor/ansvisor/) |
| [liangdabiao/GEO-Content-Optimizer-Skill](https://github.com/liangdabiao/GEO-Content-Optimizer-Skill) | 258 | GEO 是针对 AI 搜索引擎的内容优化方法，提供3个 Agent Skill 覆盖全流程。 | [SAFE](https://agentskillshub.top/skill/liangdabiao/GEO-Content-Optimizer-Skill/) |
| [cxcscmu/AutoGEO](https://github.com/cxcscmu/AutoGEO) | 245 | AutoGEO：自动学习生成引擎偏好并重写网页内容的优化框架。 | [SAFE](https://agentskillshub.top/skill/cxcscmu/AutoGEO/) |
| [Canonry/canonry](https://github.com/Canonry/canonry) | 242 | 以 Agent 为核心的 AI SEO (AEO/GEO) 运营平台 | [SAFE](https://agentskillshub.top/skill/Canonry/canonry/) |
| [mverab/eGEOagents](https://github.com/mverab/eGEOagents) | 225 | 开源生成引擎优化和答案引擎优化工具，提升内容在ChatGPT等中的排名，支持CLI、Claude Code和MCP。 | [SAFE](https://agentskillshub.top/skill/mverab/eGEOagents/) |
| [Infrasity-Labs/dev-gtm-claude-skills](https://github.com/Infrasity-Labs/dev-gtm-claude-skills) | 212 | 面向 GEO、AI 可发现性和开发者 GTM 流程的开源 Claude skills，帮助文档被 AI 系统发现、解析和引用。 | [SAFE](https://agentskillshub.top/skill/Infrasity-Labs/dev-gtm-claude-skills/) |
| [AlexjComeau/marmalade](https://github.com/AlexjComeau/marmalade) | 211 | 无需为 AEO / GEO 支付高额费用，Profound、Peec AI 和 Jam 的开源替代方案，了解 AI 向买家推荐了哪些品牌。 | [SAFE](https://agentskillshub.top/skill/AlexjComeau/marmalade/) |
| [Houseofmvps/claude-rank](https://github.com/Houseofmvps/claude-rank) | 151 | Claude Code 插件，分析网站无法被 AI 引用的原因并自动修复发现文件，包含 10 个扫描器和 170 多条规则。 | [SAFE](https://agentskillshub.top/skill/Houseofmvps/claude-rank/) |
| [OranAi-Ltd/orangeo-ai-visibility-skill](https://github.com/OranAi-Ltd/orangeo-ai-visibility-skill) | 148 | 开源GEO/AEO技能，检查robots.txt、llms.txt、schema、引用信号、竞争差距和买家提示 | [SAFE](https://agentskillshub.top/skill/OranAi-Ltd/orangeo-ai-visibility-skill/) |
| [HeiGeAi/HeiGe-GEO-SEO](https://github.com/HeiGeAi/HeiGe-GEO-SEO) | 123 | 中国 GEO+SEO 内容优化：提升被豆包等模型引用，兼容 Claude Code/Codex/OpenClaw/Hermes，零依赖、MIT | [SAFE](https://agentskillshub.top/skill/HeiGeAi/HeiGe-GEO-SEO/) |
| [AI2HU/gego](https://github.com/AI2HU/gego) | 116 | 为您的品牌优化生成引擎，跟踪所有大型语言模型中的GEO数据 | [SAFE](https://agentskillshub.top/skill/AI2HU/gego/) |
| [alexpospekhov/searchstack-aeo](https://github.com/alexpospekhov/searchstack-aeo) | 116 | Searchstack 是开源的 AEO/GEO/SEO 技术栈，支持从 CLI 监控 Google、AI Overviews、ChatGPT、Perplex… | [SAFE](https://agentskillshub.top/skill/alexpospekhov/searchstack-aeo/) |
| [geo-team-red/geo-optimizer](https://github.com/geo-team-red/geo-optimizer) | 102 | Go 语言的可插拔 GEO 框架，内置常用策略，支持自定义策略注册 | [SAFE](https://agentskillshub.top/skill/geo-team-red/geo-optimizer/) |
| [soyenriquerocha/claude-seo-ai](https://github.com/soyenriquerocha/claude-seo-ai) | 94 | 适用于 Claude Code 的 SEO 与 AI 搜索（GEO/AEO）优化工具包，提供双评分审计与可选修复，专为 2026-2027 构建。 | [SAFE](https://agentskillshub.top/skill/soyenriquerocha/claude-seo-ai/) |
| [akii-technologies-ltd/akii-seo-ai-search-optimizer](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer) | 88 | 免费Claude Code插件，支持SEO、AEO和GEO，审计网站、优化内容、生成schema并跟踪多平台AI可见性。 | [SAFE](https://agentskillshub.top/skill/akii-technologies-ltd/akii-seo-ai-search-optimizer/) |
| [aronhy/geo-llms-toolkit](https://github.com/aronhy/geo-llms-toolkit) | 83 | 地理信息自动化工具 | [SAFE](https://agentskillshub.top/skill/aronhy/geo-llms-toolkit/) |
| [GitHiteshZope/aigeo](https://github.com/GitHiteshZope/aigeo) | 74 | Generative Engine Optimization (GEO) 让 Laravel 产品出现在 ChatGPT、Gemini、Perplexity… | [SAFE](https://agentskillshub.top/skill/GitHiteshZope/aigeo/) |
| [joanby/geo-seo-claude](https://github.com/joanby/geo-seo-claude) | 66 | 优先考虑GEO，支持SEO，优化基于AI搜索引擎的网站，结合传统SEO基础。 | [SAFE](https://agentskillshub.top/skill/joanby/geo-seo-claude/) |
| [chaitanyya/lookout](https://github.com/chaitanyya/lookout) | 57 | 跟踪、分析并改进大型语言模型的输出内容 | [SAFE](https://agentskillshub.top/skill/chaitanyya/lookout/) |
| [itsryanarmani/usegeoaeo](https://github.com/itsryanarmani/usegeoaeo) | 46 | 为网站进行 0–100 分评分，并为希望被 AI 引用的网站所有者生成 GEO/AEO 文件。 | [SAFE](https://agentskillshub.top/skill/itsryanarmani/usegeoaeo/) |
| [seo-skills/geo-audit-skill](https://github.com/seo-skills/geo-audit-skill) | 46 | 用于AI搜索的确定性GEO审计，Python命令行工具和Claude Code技能评分AI引擎阅读引用网站的能力。 | [SAFE](https://agentskillshub.top/skill/seo-skills/geo-audit-skill/) |
| [jianruntech/geo-score](https://github.com/jianruntech/geo-score) | 39 | AI 引擎是否引用你的网站？提供 0–100 准备度评分、提问和每周引用跟踪，支持 OpenAI、Perplexity、Gemini、Anthropic 和… | [SAFE](https://agentskillshub.top/skill/jianruntech/geo-score/) |
| [codextde/autoseo](https://github.com/codextde/autoseo) | 34 | 开源AI SEO与GEO平台，支持ChatGPT、Perplexity、Gemini、Claude和Google AI品牌监测、关键词研究、排名跟踪、网站审计… | [SAFE](https://agentskillshub.top/skill/codextde/autoseo/) |
| [Pautthead/seo-aeo-agent-skills](https://github.com/Pautthead/seo-aeo-agent-skills) | 31 | 面向 AI coding agent 的循证 SEO 和 AEO skill。默认无需密钥；每条评分规则均可追溯至有日期的来源。 | [SAFE](https://agentskillshub.top/skill/Pautthead/seo-aeo-agent-skills/) |
| [ForkPoint/agent-lighthouse](https://github.com/ForkPoint/agent-lighthouse) | 30 | 针对 AI 代理、LLM 爬虫、MCP 客户端和智能网络的 Lighthouse 风格审计。 | [SAFE](https://agentskillshub.top/skill/ForkPoint/agent-lighthouse/) |
| [cooleryu/opengeo](https://github.com/cooleryu/opengeo) | 27 | 面向Claude Code等工具的AI SEO与GEO skill，免API key抓取ChatGPT和Google AI回答，对比竞品并生成修复。 | [SAFE](https://agentskillshub.top/skill/cooleryu/opengeo/) |
| [followanton/sleepwalker](https://github.com/followanton/sleepwalker) | 25 | 使用 Sleepwalker 访问 AI 可见性数据和内容智能洞察，通过 MCP、API、CLI 和 Sleepwalker 应用提供。 | [SAFE](https://agentskillshub.top/skill/followanton/sleepwalker/) |
| [craftsail/craftsail-growth](https://github.com/craftsail/craftsail-growth) | 24 | 自托管的GEO与AI SEO仪表盘，跟踪ChatGPT等提及品牌，比较声量，审核网站并提供行动方案。 | [CAUTION](https://agentskillshub.top/skill/craftsail/craftsail-growth/) |
| [ilang-ai/agent-ready-geo](https://github.com/ilang-ai/agent-ready-geo) | 18 | Is your site agent-ready? Agent Ready GEO is an agent skill that takes your website to 100/100 on isitagentready.com (Level 5, Agent-Native): llms.tx… | [SAFE](https://agentskillshub.top/skill/ilang-ai/agent-ready-geo/) |
| [open-aeo/open-aeo](https://github.com/open-aeo/open-aeo) | 15 | 自托管 AEO 引用监控 MCP 服务器，追踪域名是否被 Perplexity 引用，可在 Claude Desktop 中运行。 | [SAFE](https://agentskillshub.top/skill/open-aeo/open-aeo/) |
| [Advance-Labs/aeo-toolkit](https://github.com/Advance-Labs/aeo-toolkit) | 14 | 十款 AEO/技术SEO/AI可见性工具：TypeScript 单体仓库（抓取→解析→评分引擎、MCP servers、content agents） | [SAFE](https://agentskillshub.top/skill/Advance-Labs/aeo-toolkit/) |
| [Mellowing-Potato/yanji-geo-saas](https://github.com/Mellowing-Potato/yanji-geo-saas) | 14 | 言及 Yanji GEO-SaaS：开源自托管GEO工作台，免Docker/Docker、BYOK、多项目隔离、11个skill、RAG及多引擎AI可见度监测。 | [SAFE](https://agentskillshub.top/skill/Mellowing-Potato/yanji-geo-saas/) |
| [bemoshiur/OmniRank](https://github.com/bemoshiur/OmniRank) | 14 | OmniRank 是运行在仓库内的 SEO/AEO/GEO 审计工具，定位问题源文件并显示修复差异，生成 llms.txt 和 facts.json，支持 C… | [SAFE](https://agentskillshub.top/skill/bemoshiur/OmniRank/) |
| [bytefer/geo-seo-codex](https://github.com/bytefer/geo-seo-codex) | 14 | Codex 的 GEO-first SEO 工具包，支持网站 AI 搜索可见性审计和报告生成。 | [SAFE](https://agentskillshub.top/skill/bytefer/geo-seo-codex/) |
| [koihq/koi](https://github.com/koihq/koi) | 14 | Profound 和 Peec AI 的开源替代方案。 | [SAFE](https://agentskillshub.top/skill/koihq/koi/) |
| [rob1-alt/refine-seo-geo](https://github.com/rob1-alt/refine-seo-geo) | 11 | Claude Code skill：适用于品牌的 SEO + GEO（生成式引擎优化）全流程指南，覆盖 Google 及 ChatGPT、Claude、Gem… | [SAFE](https://agentskillshub.top/skill/rob1-alt/refine-seo-geo/) |
| [geoxuexi/ruanwen](https://github.com/geoxuexi/ruanwen) | 10 | 用于中文软文写作与质检的 Claude Skill，助力通过媒体审稿并被 AI 引用。 | [SAFE](https://agentskillshub.top/skill/geoxuexi/ruanwen/) |
| [petar-teodosiev/ai-visibility-skill](https://github.com/petar-teodosiev/ai-visibility-skill) | 10 | 检测ChatGPT、Claude、Gemini、Perplexity品牌推荐并修复问题，AEO/GEO审计Agent Skill，无需账号和数据库。 | [SAFE](https://agentskillshub.top/skill/petar-teodosiev/ai-visibility-skill/) |
| [Canonry/agent-readiness](https://github.com/Canonry/agent-readiness) | 9 | Agent 就绪性审计库和工具 | [SAFE](https://agentskillshub.top/skill/Canonry/agent-readiness/) |
| [Ghanyte/geo-seo-audit](https://github.com/Ghanyte/geo-seo-audit) | 9 | 基于证据的Claude Code GEO审计工具包，支持多模型可见性、JSON-LD验证和RRF测量，无付费API，仅审计。 | [SAFE](https://agentskillshub.top/skill/Ghanyte/geo-seo-audit/) |
| [Manavarya09/citelens](https://github.com/Manavarya09/citelens) | 9 | 开源自托管的SEO和GEO工具，跟踪Google排名及ChatGPT、Claude等引用情况并提供修正方案。 | [SAFE](https://agentskillshub.top/skill/Manavarya09/citelens/) |
| [LindaHaviv/agentgeoscore](https://github.com/LindaHaviv/agentgeoscore) | 8 | 生成引擎优化—评分和评估任意网址AI代理的查找和引用效果 | [SAFE](https://agentskillshub.top/skill/LindaHaviv/agentgeoscore/) |
| [asale-ai/seo-geo-skill](https://github.com/asale-ai/seo-geo-skill) | 8 | 用于审计网站搜索和AI回答引擎的Agent技能，包含48个技能和23个子代理，无需Python或pip安装。 | [SAFE](https://agentskillshub.top/skill/asale-ai/seo-geo-skill/) |
| [jalaalrd/creator-seo](https://github.com/jalaalrd/creator-seo) | 7 | Claude skill：让创作者和个人品牌在Google和Bing上被发现，并获ChatGPT、Claude、Perplexity和Copilot推荐。 | [SAFE](https://agentskillshub.top/skill/jalaalrd/creator-seo/) |
| [shaul1991/search-visibility](https://github.com/shaul1991/search-visibility) | 7 | SEO/AEO/GEO审计CLI和MCP，检查robots.txt AI爬虫、llms.txt、索引和JSON-LD，分析Search Console及AI引用 | [SAFE](https://agentskillshub.top/skill/shaul1991/search-visibility/) |
| [staksoft/geo-seo-aeo-skill](https://github.com/staksoft/geo-seo-aeo-skill) | 7 | AI agent 技能，用于审计和生成符合 SEO、GEO 和 AEO 的网站，支持 ChatGPT、Perplexity、Google AI 概览和特色摘要。 | [SAFE](https://agentskillshub.top/skill/staksoft/geo-seo-aeo-skill/) |
| [aivisibilitycensus/geo-skills](https://github.com/aivisibilitycensus/geo-skills) | 6 | 9个GEO/AEO Claude skill：查AI搜索读页、品牌频率(置信区间)、schema、AI爬虫日志/迁移保护。AI Visibility Cens… | [SAFE](https://agentskillshub.top/skill/aivisibilitycensus/geo-skills/) |
| [blkfoxco/geo-ghost-stack-skill](https://github.com/blkfoxco/geo-ghost-stack-skill) | 6 | Agent 技能：审计和搭建用于 AI 引用信号的七层 Ghost Stack（GEO/AEO） | [SAFE](https://agentskillshub.top/skill/blkfoxco/geo-ghost-stack-skill/) |
| [jayanti-prajapati/research-first-writer](https://github.com/jayanti-prajapati/research-first-writer) | 6 | Claude Code 用于研究型文章的 skill：SERP 研究、事实账本、规则检查，不虚构“我们测试过”。 | [SAFE](https://agentskillshub.top/skill/jayanti-prajapati/research-first-writer/) |
| [micaelgomestavares/aeo-geo-bestpractices](https://github.com/micaelgomestavares/aeo-geo-bestpractices) | 6 | AI agent skill（Claude Code、Cursor、Antigravity）：优化网站 SEO、AEO、GEO，提升在 Google、Chat… | [SAFE](https://agentskillshub.top/skill/micaelgomestavares/aeo-geo-bestpractices/) |
| [trackee-API/skills](https://github.com/trackee-API/skills) | 6 | Trackee agent skills，用于通过 MCP 和 REST 追踪 AI 可见性与 SEO。 | [SAFE](https://agentskillshub.top/skill/trackee-API/skills/) |
| [Anas660/claude-seo-desk](https://github.com/Anas660/claude-seo-desk) | 5 | AI 搜索审计：SEO/AEO/GEO、AI 爬虫、llms.txt、AI 可见性、待办清单。CLI、GitHub Action、Claude Code 插件… | [SAFE](https://agentskillshub.top/skill/Anas660/claude-seo-desk/) |
| [geofn-com/open-geo](https://github.com/geofn-com/open-geo) | 5 | 开源AI原生GEO与技术审计套件，类似Lighthouse，面向ChatGPT Search、Perplexity、Google AIO、Claude。 | [SAFE](https://agentskillshub.top/skill/geofn-com/open-geo/) |
| [metawhisp/best-aeo-skill](https://github.com/metawhisp/best-aeo-skill) | 5 | Claude Code 的 AEO/GEO skill，审计、修复并监控网站在 ChatGPT、Claude、Perplexity、Gemini 等的可见性。 | [SAFE](https://agentskillshub.top/skill/metawhisp/best-aeo-skill/) |
| [optifeed/optifeed-radar](https://github.com/optifeed/optifeed-radar) | 5 | 开源AI品牌和产品可见性检查工具，支持ChatGPT、Perplexity等推荐，本地运行。 | [SAFE](https://agentskillshub.top/skill/optifeed/optifeed-radar/) |
| [wzj177/geo-friendly](https://github.com/wzj177/geo-friendly) | 5 | PHP 的生成引擎优化，使网站被 ChatGPT、Claude 等 AI 答案引擎发现。 | [SAFE](https://agentskillshub.top/skill/wzj177/geo-friendly/) |
| [Alpha-Park/generative-seo-skill](https://github.com/Alpha-Park/generative-seo-skill) | 0 | Generative Engine Optimization (GEO) agent 用于审核和重写产品文案，提高引用概率。 | [SAFE](https://agentskillshub.top/skill/Alpha-Park/generative-seo-skill/) |

<a id="type-content"></a>
## ✍️ SEO 内容写作

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-content)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [TheCraigHewitt/seomachine](https://github.com/TheCraigHewitt/seomachine) | 7.7k | 专为长篇SEO优化博客内容设计的Claude Code工作区，助力内容研究、撰写和优化。 | [SAFE](https://agentskillshub.top/skill/TheCraigHewitt/seomachine/) |
| [gbessoni/seobuild-onpage](https://github.com/gbessoni/seobuild-onpage) | 272 | SEOBuild Onpage 是基于 DeerFlow 的 AI 代理，生成符合 2026 SEO 和 GEO 策略的排名页面，支持竞争分析、实体共识和验证… | [SAFE](https://agentskillshub.top/skill/gbessoni/seobuild-onpage/) |
| [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills) | 106 | 使用 Claude Code 将文章转化为 SEO 博客和 AI 数字人短视频，并由 Postiz 定时发布。 | [SAFE](https://agentskillshub.top/skill/gitroomhq/postiz-content-skills/) |
| [rediumvex/seo-blog-writer-claude](https://github.com/rediumvex/seo-blog-writer-claude) | 84 | SEO博客写作Claude skill，将网址、笔记或主题转为符合SEO的自然博客文章，自动生成标题、描述、FAQ和目录，能通过AI检测。 | [SAFE](https://agentskillshub.top/skill/rediumvex/seo-blog-writer-claude/) |
| [octolens/seo-page-builder](https://github.com/octolens/seo-page-builder) | 57 | Octolens MCP 的 SEO 页面研究内容 | [SAFE](https://agentskillshub.top/skill/octolens/seo-page-builder/) |
| [tiagolemos05/claude-mcps-and-prompts](https://github.com/tiagolemos05/claude-mcps-and-prompts) | 56 | 使用 Claude 和 MCP 自动生成 SEO 博客，包含 n8n 工作流、提示和风格指南。 | [SAFE](https://agentskillshub.top/skill/tiagolemos05/claude-mcps-and-prompts/) |
| [Kitful/seo-skills](https://github.com/Kitful/seo-skills) | 37 | 免费 agent skills，用于不像AI写的SEO文章、站内SEO、商店和产品营销，适用于 Claude Code、Codex 等 agent。 | [SAFE](https://agentskillshub.top/skill/Kitful/seo-skills/) |
| [jadedagher/seo-agent-stack](https://github.com/jadedagher/seo-agent-stack) | 24 | 基于Claude Code的开源AI代理系统，支持SEO内容分析、规划、撰写、质检和发布到Webflow CMS。 | [SAFE](https://agentskillshub.top/skill/jadedagher/seo-agent-stack/) |
| [silennsong/etsy-listing-helper](https://github.com/silennsong/etsy-listing-helper) | 18 | Claude Code Agent Skill：将POD产品规格和照片转为可复制的Etsy列表内容（标题、13个SEO标签、描述、官方分类路径、属性） | [SAFE](https://agentskillshub.top/skill/silennsong/etsy-listing-helper/) |
| [weipanux/seo-geo-blog-writer](https://github.com/weipanux/seo-geo-blog-writer) | 17 | Claude skill 用于创建同时优化传统搜索引擎和生成式 AI 引用的博客文章 | [SAFE](https://agentskillshub.top/skill/weipanux/seo-geo-blog-writer/) |
| [walterwritesai/walter-skills](https://github.com/walterwritesai/walter-skills) | 16 | Claude SEO skills：AI humanizer、AI detection bypass、关键词、QC、本地SEO、程序化SEO、内容改写；MIT… | [SAFE](https://agentskillshub.top/skill/walterwritesai/walter-skills/) |
| [pipulate/pipulate](https://github.com/pipulate/pipulate) | 15 | 基于 Nix、FastHTML 和 HTMX 的本地优先 AI SEO 软件 | [SAFE](https://agentskillshub.top/skill/pipulate/pipulate/) |
| [viren040/content-seo-orchestrator](https://github.com/viren040/content-seo-orchestrator) | 15 | Claude Code 本地内容 SEO 流程：研究→简报→写作→评分→发布→IndexNow，15 分钟/天，约 0.45 美元/篇，MIT 许可。 | [SAFE](https://agentskillshub.top/skill/viren040/content-seo-orchestrator/) |
| [alexsorokoletov/seo-quality-rater](https://github.com/alexsorokoletov/seo-quality-rater) | 13 | Claude Code/Codex skill：发布前按 Google 搜索质量指南（E-E-A-T、Needs Met）检查页面，附依据决定发布、修改或停止。 | [SAFE](https://agentskillshub.top/skill/alexsorokoletov/seo-quality-rater/) |
| [egebese/suparank](https://github.com/egebese/suparank) | 12 | 基于AI的Claude Code SEO内容创作工具，支持关键词研究、文章写作和发布。 | [SAFE](https://agentskillshub.top/skill/egebese/suparank/) |
| [behzadsp/humanized-writing-skill](https://github.com/behzadsp/humanized-writing-skill) | 11 | 不依赖特定 agent 的 skill，用于撰写自然、人性化、注重 SEO 的文章和博客内容，避免机械化 AI 语言。 | [SAFE](https://agentskillshub.top/skill/behzadsp/humanized-writing-skill/) |
| [noelceta/content-engine](https://github.com/noelceta/content-engine) | 10 | 用 Claude Code + DataForSEO 替代 Outrank：关键词研究、简报、草稿、编辑 agent 和 WordPress 发布 | [SAFE](https://agentskillshub.top/skill/noelceta/content-engine/) |
| [becomezain/ai-website-system](https://github.com/becomezain/ai-website-system) | 8 | 基于 Claude 的多 agent 本地 SEO 落地页生成器，生成带 JSON-LD schema 的城市落地页，由 VS Code 中的 Claude… | [SAFE](https://agentskillshub.top/skill/becomezain/ai-website-system/) |
| [nickwinder/klaude-blog](https://github.com/nickwinder/klaude-blog) | 8 | 基于Claude Code agent的AI博客自动化模板，实现自动调研、写作、SEO优化和社交媒体生成。 | [SAFE](https://agentskillshub.top/skill/nickwinder/klaude-blog/) |
| [NicoSKOOL/seo-content-writer](https://github.com/NicoSKOOL/seo-content-writer) | 7 | AI Ranking 提供的免费 Claude skill：撰写会被引用的文章，而非 AI 垃圾内容。 | [SAFE](https://agentskillshub.top/skill/NicoSKOOL/seo-content-writer/) |
| [fajela/seobaza-writer](https://github.com/fajela/seobaza-writer) | 7 | Claude skill：用SEO Baza风格撰写乌克兰语SEO内容，包括新闻、文章、摘要和社交媒体帖子 | [SAFE](https://agentskillshub.top/skill/fajela/seobaza-writer/) |
| [ibangtam/skill-seo-co-ban](https://github.com/ibangtam/skill-seo-co-ban) | 7 | 3个越南语SEO Claude skill：关键词研究→大纲→写作，无需付费工具 | [SAFE](https://agentskillshub.top/skill/ibangtam/skill-seo-co-ban/) |
| [ivankuznetsov/claude-seo](https://github.com/ivankuznetsov/claude-seo) | 7 | Claude Code 的 Agentic SEO 技能 | [SAFE](https://agentskillshub.top/skill/ivankuznetsov/claude-seo/) |
| [TrendTweekers/article-autopilot](https://github.com/TrendTweekers/article-autopilot) | 6 | 可直接使用的 Claude Code skill 包：生成抗 AI 识别的 SEO 文章，研究→写作→E-E-A-T 审核，支持任意网站或语言配置。 | [SAFE](https://agentskillshub.top/skill/TrendTweekers/article-autopilot/) |
| [puneetindersingh/bulk-ai-cli-connector](https://github.com/puneetindersingh/bulk-ai-cli-connector) | 6 | Bulk AI CLI Connector：Claude、ChatGPT和MCP agent接入WordPress，编辑SEO数据和页面内容，支持撤销。 | [SAFE](https://agentskillshub.top/skill/puneetindersingh/bulk-ai-cli-connector/) |
| [AutomateLab-tech/publishing-skills](https://github.com/AutomateLab-tech/publishing-skills) | 5 | 三个可组合的Claude技能，用于Ghost CMS的长尾SEO博客主题研究、草稿发布和SVG图形生成。 | [SAFE](https://agentskillshub.top/skill/AutomateLab-tech/publishing-skills/) |
| [Moksa1123/rankmath-seo-wp](https://github.com/Moksa1123/rankmath-seo-wp) | 5 | Rank Math SEO compliant WordPress article writer skill. Battle-tested on moksaweb.com. Compatible with Claude Code, Cursor, Codex CLI, Gemini CLI, De… | [SAFE](https://agentskillshub.top/skill/Moksa1123/rankmath-seo-wp/) |
| [jackzhang1314/b2b-seo-onpage](https://github.com/jackzhang1314/b2b-seo-onpage) | 5 | 独立可安装的 B2B On-page SEO Skill：行业词库、SERP 与竞品研究、Title 和正文优化。 | [SAFE](https://agentskillshub.top/skill/jackzhang1314/b2b-seo-onpage/) |
| [juneadkhan/seo-tool-builder](https://github.com/juneadkhan/seo-tool-builder) | 5 | 用于查找免费构建工具、发布首个页面并检查 SEO 的 Claude Code 和 Codex skill，MIT 许可。 | [SAFE](https://agentskillshub.top/skill/juneadkhan/seo-tool-builder/) |
| [loganriebel/seo_agent_pipeline](https://github.com/loganriebel/seo_agent_pipeline) | 5 | 使用 Claude Code skills 构建的10阶段SEO内容流程，每步后有人审核。 | [SAFE](https://agentskillshub.top/skill/loganriebel/seo_agent_pipeline/) |
| [nitsan-technologies/ns_t3ai](https://github.com/nitsan-technologies/ns_t3ai) | 5 | T3AI：TYPO3 一体化 AI 扩展 | [SAFE](https://agentskillshub.top/skill/nitsan-technologies/ns_t3ai/) |
| [weitzu-com/ai-article-factory](https://github.com/weitzu-com/ai-article-factory) | 5 | AI Article Factory 是一个 Claude Code 技能，将任何内容生成带插图、SEO和地理优化的文章及网站/LinkedIn/X 文案，自… | [SAFE](https://agentskillshub.top/skill/weitzu-com/ai-article-factory/) |

<a id="type-links"></a>
## 🔗 外链建设与外链审计

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-links)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [flaqai/backlink_skills](https://github.com/flaqai/backlink_skills) | 980 | 提交网址到免费网站的技能，帮助网站获取更多流量和反向链接。 | [SAFE](https://agentskillshub.top/skill/flaqai/backlink_skills/) |
| [s87343472/backlink-pilot](https://github.com/s87343472/backlink-pilot) | 460 | 独立开发者自动提交产品到目录网站、精选列表和搜索引擎的工具集 | [SAFE](https://agentskillshub.top/skill/s87343472/backlink-pilot/) |
| [Bomx/qwoted-seo-backlinks-skill](https://github.com/Bomx/qwoted-seo-backlinks-skill) | 175 | Claude Code skill：通过AI代理在Qwoted寻找PR和反向链接机会，构建带来源的统计页面并向记者推介。 | [SAFE](https://agentskillshub.top/skill/Bomx/qwoted-seo-backlinks-skill/) |
| [chenchaoge/seo-ai-link](https://github.com/chenchaoge/seo-ai-link) | 87 | seo-ai-link：独立站外链 Skill，含竞品挖掘、外链库、AI发布、收录回访和报表 | [SAFE](https://agentskillshub.top/skill/chenchaoge/seo-ai-link/) |
| [zhuyansen/backlink-guard](https://github.com/zhuyansen/backlink-guard) | 80 | 提交前检查链接来源，核实收录信息，审计反向链接中的垃圾链接模式。CLI 和 agent skill。 | [SAFE](https://agentskillshub.top/skill/zhuyansen/backlink-guard/) |
| [m4mansoor/seo-agent](https://github.com/m4mansoor/seo-agent) | 8 | 开源SEO外链agent。MCP让Claude、Cursor、Codex或ChatGPT规划并建已验外链。WordPress、Shopify、桌面应用开发中。 | [SAFE](https://agentskillshub.top/skill/m4mansoor/seo-agent/) |
| [zhuyansen/backlink-spam-list](https://github.com/zhuyansen/backlink-spam-list) | 0 | 共享建立或出售垃圾外链的网站列表，每项附有可核查的证据 | [*待评级*](https://agentskillshub.top/skill/zhuyansen/backlink-spam-list/) |

<a id="type-marketing"></a>
## 📣 含 SEO 的营销合集

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/seo-tools/#type-marketing)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Gingiris-1031/gingiris-skills"><img src="assets/previews/Gingiris-1031__gingiris-skills.jpg" width="260" alt="Gingiris-1031/gingiris-skills"></a><br><sub><a href="https://github.com/Gingiris-1031/gingiris-skills">Gingiris-1031/gingiris-skills</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/dgtldept/claude-marketing"><img src="assets/previews/dgtldept__claude-marketing.jpg" width="260" alt="dgtldept/claude-marketing"></a><br><sub><a href="https://github.com/dgtldept/claude-marketing">dgtldept/claude-marketing</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/MoizIbnYousaf/marketing-cli"><img src="assets/previews/MoizIbnYousaf__marketing-cli.jpg" width="260" alt="MoizIbnYousaf/marketing-cli"></a><br><sub><a href="https://github.com/MoizIbnYousaf/marketing-cli">MoizIbnYousaf/marketing-cli</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 70.7k | Claude Code 和 AI agents 的营销 skills，涵盖 CRO、文案、SEO、分析和增长工程。 | [SAFE](https://agentskillshub.top/skill/coreyhaines31/marketingskills/) |
| [Ryze-AI-Adgent/marketing-engineering-skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills) | 10.3k | Claude 营销 skill：49 个，支持 Claude Code、claude.ai，涵盖 Google Ads、Meta Ads、SEO、AI vis… | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/marketing-engineering-skills/) |
| [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) | 4.5k | 开源的SEO、GEO和营销技能，供AI agent使用。 | [SAFE](https://agentskillshub.top/skill/nowork-studio/notfair-plugin/) |
| [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | 3.3k | 作为AI营销人员的120项技能，涵盖7个领域和8个审核环节。 | [SAFE](https://agentskillshub.top/skill/aaron-he-zhu/aaron-marketing-skills/) |
| [zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | 3.1k | Claude Code 营销套件：15 个营销 skill，配合并行 subagent，支持网站审计、文案、邮件序列、广告、内容日历、竞品情报和客户 PDF… | [SAFE](https://agentskillshub.top/skill/zubair-trabzada/ai-marketing-claude/) |
| [ReScienceLab/opc-skills](https://github.com/ReScienceLab/opc-skills) | 2.0k | 个体创业者的 agent 技能 | [SAFE](https://agentskillshub.top/skill/ReScienceLab/opc-skills/) |
| [tsingyuai/growth-lab](https://github.com/tsingyuai/growth-lab) | 1.9k | 开源端到端增长工具，理解产品、获取数据、研究市场、执行行动并自我改进。 | [SAFE](https://agentskillshub.top/skill/tsingyuai/growth-lab/) |
| [gooseworks-ai/goose-skills](https://github.com/gooseworks-ai/goose-skills) | 1.4k | 面向 Claude Code、Codex、Cursor 的增长与GTM skill及数据API库，用于广告、社媒、内容、获客、SEO和数据抓取 | [SAFE](https://agentskillshub.top/skill/gooseworks-ai/goose-skills/) |
| [rampstackco/claude-skills](https://github.com/rampstackco/claude-skills) | 1.2k | 不依赖技术栈的 Claude Skills，覆盖网站全生命周期：品牌、设计、内容、SEO、开发、运维、增长和研究。构建、发布、审计、优化。 | [SAFE](https://agentskillshub.top/skill/rampstackco/claude-skills/) |
| [kostja94/marketing-skills](https://github.com/kostja94/marketing-skills) | 1.2k | 营销用160+开源 skill：SEO、内容、40+页面、付费广告、渠道策略；支持 Cursor、Claude Code、OpenClaw。 | [SAFE](https://agentskillshub.top/skill/kostja94/marketing-skills/) |
| [boringmarketer/boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) | 1.2k | 32个营销 skill，适用于 AI agent：研究、定位、文案、页面、SEO、AI 搜索、广告、邮件和内容，另含本地商家套件。MIT。 | [SAFE](https://agentskillshub.top/skill/boringmarketer/boring-marketing-skills/) |
| [LeoYeAI/openclaw-marketing-skills](https://github.com/LeoYeAI/openclaw-marketing-skills) | 1.1k | 33 个经过实战检验的 OpenClaw 代理营销技能，由 MyClaw.ai 提供支持 | [SAFE](https://agentskillshub.top/skill/LeoYeAI/openclaw-marketing-skills/) |
| [indranilbanerjee/digital-marketing-pro](https://github.com/indranilbanerjee/digital-marketing-pro) | 1.1k | 开源AI营销操作系统，支持策略、SEO、AEO/GEO、付费媒体、内容、CRM和分析，基于品牌背景、人类审核和可验证输出。 | [SAFE](https://agentskillshub.top/skill/indranilbanerjee/digital-marketing-pro/) |
| [OpenClaudia/openclaudia-skills](https://github.com/OpenClaudia/openclaudia-skills) | 787 | 77 个开源营销 skill，适用于 Claude Code、Codex 和其他 AI 编程 agent，涵盖 SEO、内容、邮件、广告、分析和增长。 | [SAFE](https://agentskillshub.top/skill/OpenClaudia/openclaudia-skills/) |
| [Varnan-Tech/opendirectory](https://github.com/Varnan-Tech/opendirectory) | 736 | 为讨厌营销的创始人打造的 AI Agent 技能 | [SAFE](https://agentskillshub.top/skill/Varnan-Tech/opendirectory/) |
| [unifapi-agent/agents](https://github.com/unifapi-agent/agents) | 643 | 开源营销代理，支持Claude、ChatGPT、Codex等，提供SEO审核、本地SEO、KOL定价、社交监听和竞争情报。 | [SAFE](https://agentskillshub.top/skill/unifapi-agent/agents/) |
| [Pluviobyte/saas-growth-agents](https://github.com/Pluviobyte/saas-growth-agents) | 606 | SaaS：新词找站外链目录抖音评论skill社媒分析；Grok Bot Muse Dot Hermes OpenClaw Claude Code Codex | [SAFE](https://agentskillshub.top/skill/Pluviobyte/saas-growth-agents/) |
| [Gingiris-1031/gingiris-skills](https://github.com/Gingiris-1031/gingiris-skills) | 329 | 基于实证的 AI skills，用于研究、内容、SEO/GEO 和增长，提供双语指南、完整实操示例和按任务安装。 | [SAFE](https://agentskillshub.top/skill/Gingiris-1031/gingiris-skills/) |
| [dgtldept/claude-marketing](https://github.com/dgtldept/claude-marketing) | 288 | 57个开源Claude Code营销skill，提供广告、GA4、Shopify、SEO等评分审计，兼容Cursor、Copilot、Gemini CLI。 | [SAFE](https://agentskillshub.top/skill/dgtldept/claude-marketing/) |
| [davidpc007/openclaw-marketing-skills](https://github.com/davidpc007/openclaw-marketing-skills) | 190 | openclaw 提供涵盖CRO、文案、SEO、付费广告、增长和GTM的38个agent技能 | [SAFE](https://agentskillshub.top/skill/davidpc007/openclaw-marketing-skills/) |
| [marcosmodly/marketing-skill](https://github.com/marcosmodly/marketing-skill) | 180 | Claude Code 插件含12个营销技能，支持竞品调研、内容日历、SEO简报、广告文案、冷启动、短视频包和社区发布，支持通过 webhook 或平台 AP… | [SAFE](https://agentskillshub.top/skill/marcosmodly/marketing-skill/) |
| [kursku/skills](https://github.com/kursku/skills) | 174 | 包含2300多个Claude AI技能，涵盖市场营销、销售、SEO和开发等领域 | [SAFE](https://agentskillshub.top/skill/kursku/skills/) |
| [hyperfx-ai/marketing-skills](https://github.com/hyperfx-ai/marketing-skills) | 159 | AI 代理的营销技能，包括付费广告、社交媒体、SEO、竞品调研、创意生成、邮件和分析，由 Hyper MCP 提供支持。 | [SAFE](https://agentskillshub.top/skill/hyperfx-ai/marketing-skills/) |
| [JasonColapietro/suede-creator-skills](https://github.com/JasonColapietro/suede-creator-skills) | 124 | 面向SEO、AI搜索可见性、转化文案、营销策略和业务运营的开源AI skill；提供Claude Code和Codex可复用工作流，以及代码审查、应用交付和创… | [SAFE](https://agentskillshub.top/skill/JasonColapietro/suede-creator-skills/) |
| [cognyai/claude-code-marketing-skills](https://github.com/cognyai/claude-code-marketing-skills) | 122 | Claude Code 的营销 skills：SEO 审计与实施、广告分析和优化。免费 skills 无需账号；$9/月获取实时 Search Console… | [SAFE](https://agentskillshub.top/skill/cognyai/claude-code-marketing-skills/) |
| [adityaarsharma/youtube-marketing-skills](https://github.com/adityaarsharma/youtube-marketing-skills) | 118 | 开源的 YouTube 增长工具包：21 个 AI 命令，不绑定特定 agent | [SAFE](https://agentskillshub.top/skill/adityaarsharma/youtube-marketing-skills/) |
| [LeadMagic/gtm-skills](https://github.com/LeadMagic/gtm-skills) | 109 | GTM agent 技能，适用于 Claude Code、Codex 和 GitHub Copilot：销售、营销、SEO、RevOps、客户研究手册及模板 | [SAFE](https://agentskillshub.top/skill/LeadMagic/gtm-skills/) |
| [ScaleBrick/founder-marketing-skills](https://github.com/ScaleBrick/founder-marketing-skills) | 97 | 开源营销技能，包含关键词研究、增长策略、社交搜索审计和竞争分析。 | [SAFE](https://agentskillshub.top/skill/ScaleBrick/founder-marketing-skills/) |
| [aiagentslibrary/awesome-gemini-spark-skills](https://github.com/aiagentslibrary/awesome-gemini-spark-skills) | 89 | 29个免费Gemini skills，支持Gmail、Calendar、Drive、Docs、Sheets、SEO等，面向Gemini chats和Task。 | [SAFE](https://agentskillshub.top/skill/aiagentslibrary/awesome-gemini-spark-skills/) |
| [superamped/ai-marketing-skills](https://github.com/superamped/ai-marketing-skills) | 78 | 面向 Claude Code、Cursor、Codex 等 coding agent 的开源 AI 营销 skills，支持 SEO、文案、竞品调研、广告活动… | [SAFE](https://agentskillshub.top/skill/superamped/ai-marketing-skills/) |
| [cgallic/kai-cmo-harness](https://github.com/cgallic/kai-cmo-harness) | 72 | Claude Code 和 Codex 的开源营销工具，提供 SEO、内容、邮件、广告、发布、CRO 和 AI 搜索可见性 skills，由 Talk To… | [SAFE](https://agentskillshub.top/skill/cgallic/kai-cmo-harness/) |
| [AgriciDaniel/marketing-skill-pack](https://github.com/AgriciDaniel/marketing-skill-pack) | 58 | 一键安装所有 AI Marketing Hub 工具：Claude SEO、Claude Blog、Skill Forge、WP MCP Ultimate | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/marketing-skill-pack/) |
| [shalintripathi/saas-marketing-agents](https://github.com/shalintripathi/saas-marketing-agents) | 58 | Claude Code 的 AI 营销代理，涵盖 90 个代理和 19 个技能，支持 SEO、内容运营、付费媒体、社交监听、邮件、产品驱动增长、创始人主导市场… | [SAFE](https://agentskillshub.top/skill/shalintripathi/saas-marketing-agents/) |
| [smithjohn78390/smith--skills](https://github.com/smithjohn78390/smith--skills) | 53 | Claude Code和Codex技能：内容创作、客服、市场调研、SEO、Agent工作流、Grok X实时抓取与评审工具 | [SAFE](https://agentskillshub.top/skill/smithjohn78390/smith--skills/) |
| [rdoser13/free-claude-skills](https://github.com/rdoser13/free-claude-skills) | 43 | Claude Code 的 15 个 Claude 营销 skill：SEO、关键词研究、CRO、内容策略、落地页、短视频和反低质内容质量门槛。 | [SAFE](https://agentskillshub.top/skill/rdoser13/free-claude-skills/) |
| [MoizIbnYousaf/marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) | 42 | Claude Code、Codex等agent的AI营销官，用53个skill、Blood Studio和Blood Browser替代社媒与SEO/AEO工具 | [SAFE](https://agentskillshub.top/skill/MoizIbnYousaf/marketing-cli/) |
| [rediumvex/ai-marketing-claude](https://github.com/rediumvex/ai-marketing-claude) | 40 | Claude Code 的营销运营工具包，包含 12 个技能、5 个子代理和 Python 脚本，用于审计、CRO、SEO、文案、邮件、广告和客户报告。 | [SAFE](https://agentskillshub.top/skill/rediumvex/ai-marketing-claude/) |
| [Gingiris/gingiris-skills](https://github.com/Gingiris/gingiris-skills) | 24 | Gingiris Growth Skills for Claude Code 包含 SEO/GEO 巡查、Jekyll 博客发布和 Product Hunt… | [SAFE](https://agentskillshub.top/skill/Gingiris/gingiris-skills/) |
| [ekinciio/saas-growth-marketing-skills](https://github.com/ekinciio/saas-growth-marketing-skills) | 19 | Claude Code 技能合集，涵盖 ASO、GEO/SEO、CRO、PLG 漏斗、留存、定价、竞争情报等15项技能。 | [SAFE](https://agentskillshub.top/skill/ekinciio/saas-growth-marketing-skills/) |
| [BeatAPI/BeatCMO](https://github.com/BeatAPI/BeatCMO) | 17 | 面向SaaS、AI产品与全球网站的开源AI CMO skills：证据优先增长诊断、SEE→BET→SHIP→LEARN闭环及32个BeatAPI多模态创意模型 | [SAFE](https://agentskillshub.top/skill/BeatAPI/BeatCMO/) |
| [LuCheremisina/marketing-skills](https://github.com/LuCheremisina/marketing-skills) | 17 | 用于研究、SEO/GEO、Yandex广告分析和专业内容的AI营销技能。27个营销工作流+14个可选工程技能。 | [SAFE](https://agentskillshub.top/skill/LuCheremisina/marketing-skills/) |
| [XuHo-IT/Content-Agent-Kit](https://github.com/XuHo-IT/Content-Agent-Kit) | 14 | 面向 agentic IDEs（Claude Code、Antigravity）的内容与9:16视频工具包：抓取→SEO/GEO起草→审核→社交发布与视频生成… | [SAFE](https://agentskillshub.top/skill/XuHo-IT/Content-Agent-Kit/) |
| [twominutereports/marketing-skills](https://github.com/twominutereports/marketing-skills) | 11 | Claude Marketing Skills 用于 SEO、PPC 和电商报告、分析及自动化，通过 MCP 实现。 | [SAFE](https://agentskillshub.top/skill/twominutereports/marketing-skills/) |
| [tymoshenko-dmytro/claude-marketing-skills](https://github.com/tymoshenko-dmytro/claude-marketing-skills) | 10 | Claude Code 营销 skills：竞品研究、广告库、SEO（Search Console、Ahrefs）、GA4、广告图、视频、文案评审；MIT插件 | [SAFE](https://agentskillshub.top/skill/tymoshenko-dmytro/claude-marketing-skills/) |
| [berkantshn/marketingskills-tr](https://github.com/berkantshn/marketingskills-tr) | 8 | 适用于 Claude Code 的土耳其本地化营销技能：电商、SEO、广告、订阅、移动应用，由 FALCREB 制作。 | [SAFE](https://agentskillshub.top/skill/berkantshn/marketingskills-tr/) |
| [tianqishi1/marketing-skills-cn](https://github.com/tianqishi1/marketing-skills-cn) | 8 | 28个国内营销Skills（Codex/Claude Code），涵盖广告电商投放诊断、内容种草、直播私域、SEO、社交搜索、GEO与广告法合规，零MCP依赖。 | [SAFE](https://agentskillshub.top/skill/tianqishi1/marketing-skills-cn/) |
| [tns-research/fog-agents](https://github.com/tns-research/fog-agents) | 8 | 面向早期创业者：市场信号、首批用户、SEO、落地页、外联。支持 Claude Code、Cursor、Codex CLI、Gemini CLI。 | [SAFE](https://agentskillshub.top/skill/tns-research/fog-agents/) |
| [unempyd/revenueos](https://github.com/unempyd/revenueos) | 8 | 连接业务，RevenueOS 发现机会，执行收入相关工作并进行效果测量，自托管，MIT 许可。 | [SAFE](https://agentskillshub.top/skill/unempyd/revenueos/) |
| [Ryze-AI-Adgent/ads-seo-cursor-plugin](https://github.com/Ryze-AI-Adgent/ads-seo-cursor-plugin) | 7 | 付费广告和SEO的Ryze AI Cursor插件，接入Google Ads、Meta Ads、GA4、Google Search Console等营销数据源 | [SAFE](https://agentskillshub.top/skill/Ryze-AI-Adgent/ads-seo-cursor-plugin/) |
| [AI-Marketing-OS-LTD/cmo-so-skills](https://github.com/AI-Marketing-OS-LTD/cmo-so-skills) | 6 | 基于 CMO.so MCP server，用 Claude Code 的 Maggie 和其他 agent 执行营销的 skill。 | [SAFE](https://agentskillshub.top/skill/AI-Marketing-OS-LTD/cmo-so-skills/) |
| [oyusypenko/creo](https://github.com/oyusypenko/creo) | 5 | Claude Code AI 设计评审、UX分析、SEO审计、内容生成、DevOps与测试工具包，含12个skill和12个并行subagent，一行安装。 | [SAFE](https://agentskillshub.top/skill/oyusypenko/creo/) |
| [ranjeeetvimal/growth-skills](https://github.com/ranjeeetvimal/growth-skills) | 5 | 开源 agent 技能，支持创始人驱动增长，涵盖 PLG 策略、SEO 和社交媒体增长，兼容 Claude Code、Cursor、Gemini CLI 及任… | [SAFE](https://agentskillshub.top/skill/ranjeeetvimal/growth-skills/) |

**安全评级**是 AgentSkillsHub 对仓库 README 和安装步骤的评级。*待评级*表示目录还没评到它。

预览图是各项目 README 里图片的缩小副本,只收录采用宽松许可证的项目,版权归原作者所有。来源和许可证见 [assets/previews/NOTICE.md](assets/previews/NOTICE.md)。如需移除请提 issue。

## 相关合集

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) —— 同样做法的合集。

## 推荐仓库

提一个 issue 附上 GitHub 链接。它会走和每个条目一样的评审;决定上不上榜的是上面的规则,不是星数。

---

机器可读版本:[`data/skills.json`](data/skills.json)。生成于 2027-01-02。
