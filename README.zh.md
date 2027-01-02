<div align="center">

# 李相善 (Sangseon Lee)

**AI 安全 · AI Vibe Coding · AI 自动化讲师 · 技术作者 · 小而实用工具的构建者**

<sub>编程与 IT 教学 13 年 · Google Play 应用 79 款 · Roblox 游戏 19 款已发布 · Udemy 2 门、Inflearn 3 门课程 · 技术书 8 本 · Telegram 4,100 人社群</sub>

![公开仓库](https://img.shields.io/badge/open--source_repos-40-1f6feb?style=flat-square)
![星标](https://img.shields.io/badge/stars-435-1f6feb?style=flat-square)
![Google Play](https://img.shields.io/badge/Google_Play-79_apps-34a853?style=flat-square)
![Roblox](https://img.shields.io/badge/Roblox-19_games-e2231a?style=flat-square)
![Udemy](https://img.shields.io/badge/Udemy-2_courses-a435f0?style=flat-square)
![Inflearn](https://img.shields.io/badge/Inflearn-3_courses-00c471?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram-4%2C100-229ed9?style=flat-square)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh.md)

[![skillweight](https://img.shields.io/badge/%E2%9A%96_skillweight-Agent_Skill_context_weight-0b0f19?style=for-the-badge&logo=github)](https://github.com/lsszz2100/skillweight)
[![skilltrigger](https://img.shields.io/badge/%F0%9F%8E%AF_skilltrigger-Agent_Skill_trigger_evals-0b0f19?style=for-the-badge&logo=github)](https://github.com/lsszz2100/skilltrigger)
[![VibeHacking](https://img.shields.io/badge/%E2%9A%94_VibeHacking-107%E2%98%85-0b0f19?style=for-the-badge&logo=github)](https://github.com/lsszz2100/VibeHacking)

</div>

---

## 新动态 · 2027 年 1 月

**[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** — CCAR-F 学习指南的 50 道练习题现在变成了可直接在浏览器打开的互动测验。练习模式选中后立即显示答案、解析和复习章节链接；考试模式增加每题 2 分钟计时、标记复查、题目面板和统一提交评分；结果页按领域汇总正确率并列出所有错题。单个自包含的 `docs/quiz.html`（无需安装、无需联网）由 `tools/build_quiz.py` 从 Markdown 原文生成，21 项测试验证。

[**打开练习测验 →**](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)

```bash
python3 tools/build_quiz.py           # rebuild docs/quiz.html + docs/quiz-data.json from Ch.26
python3 tools/build_quiz.py --check   # fail if committed output is stale
python3 -m unittest discover -s tests # 21 tests
```

| 最新发布 | 功能 |
| --- | --- |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | CCAR-F 学习指南与 50 题互动测验（`docs/quiz.html`，离线）：即时解析的练习模式，带计时、标记复查与题目面板的考试模式，按领域的正确率和错题本。由 `tools/build_quiz.py` 从 Markdown 原文生成，21 项测试。 |
| **[skillweight](https://github.com/lsszz2100/skillweight)** | Agent Skills 上下文重量：规范检查、启动·正文·引用 token 估算（`Refs`）、描述与正文重叠检查、未引用文件检查，基线快照关卡（`--baseline`、`--max-growth`），以及 GitHub 代码扫描用的 SARIF 2.1.0 报告（`--sarif`）。无依赖，117 项测试，Python 3.9–3.13 CI。 |
| **[skilltrigger](https://github.com/lsszz2100/skilltrigger)** | Agent Skills 触发率评估。无依赖，84 项测试，Python 3.9–3.13 CI。`--jobs N` 并行运行、`--save`、`--compare` 基准比较，CI 输出（`--md` Markdown 报告、`--badge` shields.io endpoint 徽章），以及 `--suggest` 描述诊断（漏触发里缺的词、误导误触发的共享词、重复出现的词）。 |
| **[research-brief-kit](https://github.com/lsszz2100/research-brief-kit)** | 一条命令生成有出处的韩语市场调研简报（Markdown，可选 MP3 语音）——由 You.com Search、Nimble Search/Extract 与 Murf TTS 驱动。抽取式，不会编造引用；支持 `--max-per-domain`、`--exclude-domain` 与 `--diff` 清单比较。38 项测试。 |
| **[release-scope](https://github.com/lsszz2100/release-scope)** | 发布前检查暂存的 Git 变更——提交范围用 `--range`，`HEAD` 全部文件用 `--all`——中的凭据模式和个人信息，且不打印匹配到的值。`--install-hook` 提交前钩子，34 项测试。 |
| **[agentspend](https://github.com/lsszz2100/agentspend)** | 仅用本地日志查看 Claude Code 与 Codex CLI 的 token 用量：周/月汇总、与上一周期比较、CSV 导出。 |
| **[autolog](https://github.com/lsszz2100/autolog)** | Windows 韩语博客写作助手：AI 草稿、封面缩略图、定时发布。 |
| **[claude-code-master-class](https://github.com/lsszz2100/claude-code-master-class)** | 从安装到上下文工程的 17 章韩语课程，含测验和练习场。 |
| **[grok-builders-kit](https://github.com/lsszz2100/grok-builders-kit)** | 无依赖的 Grok API Python 工具包：流式输出、保证 schema 的 JSON、实时网页与 X 搜索、图像理解（`--image`）、CLI、MCP 服务器。 |
| **[nunchi-agent](https://github.com/lsszz2100/nunchi-agent)** | 基于 LangChain Deep Agents 的补助金与竞赛资格助理：规则闸门、原文引用校验、批准后邮件、答案集评估、CSV · JSON · iCalendar 导出（75 项测试，CI）。 |

<sub>所有工具都提供英语、韩语、日语和简体中文文档。</sub>

## 近期成就

| | |
| --- | --- |
| **Claude-architect-Certification · 练习测验** | 把 Ch.26 的 50 道练习题做成互动测验（`docs/quiz.html`，单文件、离线）：练习模式即时显示解析与章节链接，考试模式含每题 2 分钟计时、标记复查与题目面板，按 720 分合格线的领域正确率，错题本与继续作答。`tools/build_quiz.py` 由 Markdown 原文生成（`--check` 检查是否过期），21 项测试。 |
| **skilltrigger v0.5.0** | 用 `--suggest` 做描述诊断：漏触发的查询列出描述从未写到的查询词（`missing: repo`），误触发的查询列出与描述已经共享的词（该写边界之处），以及跨两条以上查询重复的词。同样内容进入 `--md` 的 `### Description diagnosis` 小节与 JSON 报告的 `suggestions` 对象。84 项测试，Python 3.9–3.13 CI 通过。 |
| **skillweight v0.4.0** | `--sarif FILE` 写出 GitHub 代码扫描用的 SARIF 2.1.0 日志：每条发现一条结果（`ruleId`、级别、消息、`SKILL.md` 路径），规则列表只含本次扫描出现的代码；`--sarif -` 输出到 stdout。117 项测试，Python 3.9–3.13 CI 通过。 |
| **nunchi-agent · JSON 导出** | `GET /export.json` 把仪表盘筛选、排序后的结果以结构化 JSON 返回——`exported_at`、`count`、`total`、当前 `filters`，以及每条记录的决定、截止日期（已反映延期检测）、审批状态与引用数。75 项测试。 |
| **skilltrigger v0.4.0** | CI 输出：`--md FILE` 写出 Markdown 报告（摘要、查询表、漏触发，带 `--compare` 时还有相对基线的变化；`-` 输出到 stdout），`--badge FILE` 写出五档颜色的 shields.io endpoint JSON 徽章。71 项测试，Python 3.9–3.13 CI 通过。 |
| **research-brief-kit v0.2.0** | 来源筛选先于抽取执行——`--max-per-domain N` 限制每个主机数量，`--exclude-domain LIST` 连同子域名一起排除——`--diff PREV.json` 与上一次简报比较并列出新增与消失的来源。38 项测试，Python 3.11–3.12 CI 通过。 |
| **gyeol · 演讲时间预测** | 根据演讲者备注估算总时长与每页时长，并与目标时间比较。四语言文档。 |
| **Nuri · 任务记录搜索** | 搜索已保存的任务、按状态筛选，并查看本周活动摘要。 |
| **skillweight v0.3.0** | 按需读取的引用文件权重（`Refs` 列）、正文重复（`W055`）与未引用文件（`W056`）检查、跳过技能的 `--ignore GLOB`。108 项测试，Python 3.9–3.13 CI 通过。 |
| **release-scope v0.3.0** | `--range A..B` 从末端提交的树检查分支或 PR 改动的文件，`--all` 检查 `HEAD` 跟踪的全部文件，`--install-hook` 提交前钩子。34 项测试。 |
| **kshorts-studio · Hook Doctor** | 脚本编辑器按首句、好奇心、具体性、篇幅、呼吸、行动号召 6 项为开头钩子评分并给出 S–D 等级和首要提示。四语言文档更新。 |
| **agentspend v0.2.0** | Claude Code 与 Codex CLI 的 token 用量周/月汇总（`--by week\|month`）、上一周期比较（`--compare`）、CSV 导出（`--csv`）。 |
| **课程** | Udemy 上两门 5 讲 "Claude Code" 课程（韩语、英语），Inflearn 上三门韩语课程：5 讲入门、5 讲技能与子代理，以及 2027-01-02 上线的 9 讲《用 Vibe Coding 发布一人服务》。 |
| **Google Play** | 两个账号共 79 款 Android 应用在线 — Flutter、Kotlin、Godot，AdMob 变现与商店上架均自行完成。 |
| **Roblox** | 19 款游戏已发布 — 免费游玩加少量 Robux 通行证。 |
| **赞助与额度** | Sentry OSS Sponsored Business · Neon $250 AI Gateway 额度 + extended Free 计划 · Reducto 15,000 额度 · ElevenLabs Voice Library · Cartesia 声音克隆。 |
| **媒体** | Startup Daily —《用 AI 编程代理 9 天制作 35 款手机游戏》。 |
| **kshorts-studio** | 项目库新增状态与时长筛选、当前列表汇总和 CSV 导出 — GitHub Actions CI 在 Node 20、22 上通过 462 项功能测试。 |
| **grok-builders-kit v0.4.0** | `grok-4.7` 图像理解：`grok-kit ask --image shot.png --image-detail high`（本地文件 → base64 数据 URL，JPEG、PNG、WebP、ICO，25 MiB）。默认主机改为 `api.grok.com`（2026-12-17 起 Grok API 的新地址，旧地址 `api.x.ai` 仍可用），并支持 `GROK_API_KEY` 备用密钥。145 项测试。 |
| **nunchi-agent** | 截止日历导出：`GET /export.ics` 沿用仪表盘的决定、搜索、即将截止与排序筛选，为每个即将到来的截止日期生成一个全天 iCalendar 日程——跳过静默记录与已过期截止日期，采用检测到的延期日期，并带提前一天提醒。单条记录用 `/d/<run_key>/calendar.ics`。67 项测试。 |
| **skilltrigger v0.3.0** | `--jobs N` 并行运行针对真实智能体的查询，报告顺序仍与查询文件一致（demo 智能体不变，JSON 记录 `jobs`）。59 项测试，含证明并发执行的屏障测试。 |

## 代表开源项目

| 仓库 | ★ | 简介 |
| --- | ---: | --- |
| **[VibeHacking](https://github.com/lsszz2100/VibeHacking)** | 107 | AI 时代实战安全课程：75 个章节、526 篇、4,375 关浏览器终端 CTF 靶场。 |
| **[kshorts-studio](https://github.com/lsszz2100/kshorts-studio)** | 77 | 一行主题生成韩语 9:16 短视频的 Windows 工作室 — 脚本、配音、场景图、字幕、BGM、定时上传。免费引擎，无需 API 密钥。项目库支持按状态（已完成 · 已预约 · 已发布）与时长筛选、汇总与 CSV 导出；CI 在 Node 20/22 上运行 462 项功能测试。 |
| **[Claude_100](https://github.com/lsszz2100/Claude_100)** | 69 | Claude Code 100 步课程，从首次安装到上下文工程与 agent 框架。 |
| **[Codex_King](https://github.com/lsszz2100/Codex_King)** | 52 | 写给从未打开过终端的人的 Codex 实战指南。 |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | 44 | Claude architect 认证考试指南与练习题，附 50 题互动测验（[打开](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)）。 |
| **[gyeol](https://github.com/lsszz2100/gyeol)** | 22 | 面向韩语演示文稿的 AI 工作室 — 调研过的幻灯片、演讲脚本、216 套主题、PPTX/PDF/HTML/MP4 导出。 |
| **[Nuri](https://github.com/lsszz2100/Nuri)** | 18 | AI 浏览器：读页面、做摘要、并排给出答案。 |
| **[n8n_Auto_Guide](https://github.com/lsszz2100/n8n_Auto_Guide)** | 17 | 写给非开发者的 n8n 自动化配方。 |

## 已交付的作品

| | |
| --- | --- |
| **Google Play 应用 79 款** | 从构想到发布维护全程自办 — Flutter、Kotlin、Godot，含 AdMob 变现与商店上架。 |
| **Roblox 游戏 19 款** | 带少量 Robux 通行证的免费游戏，通过每日流水线制作与更新。 |
| **Telegram 4,100 订阅者** | [@aiinnovationstudio](https://t.me/aiinnovationstudio)，每天分享 AI 工具与开源项目。 |
| **5 门视频课程** | Udemy 两门（*Claude Code in Practice* 英语、*클로드 코드 완전 입문* 韩语）与 Inflearn 三门 — 41、32、67 分钟，每讲附教材与练习。链接见下方「写作与教学」。 |
| **YouTube** | [옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) — 每分钟一个，面向小学生到长者的韩语 AI 讲解。 |
| **LinkedIn 粉丝 6,700+** | 写给实践者的 AI 辅助开发文章（[in/soulai](https://www.linkedin.com/in/soulai/)）。 |
| **技术书 8 本** | 在 WikiDocs 出版 —《GPT & Codex 100》《Claude 100》以及短视频制作与应用开发系列。 |

## 写作与教学

我在课堂里教编程、IT 与升学准备 13 年，现在做能听完的异步课程。内容都以有截止日期的初学者为准，所以上面的仓库也是从安装讲起，而不是从架构讲起。

- **Inflearn**（韩语）— [클로드 코드 완전 입문 — 설치부터 첫 자동화까지](https://www.inflearn.com/course/a-complete-beginners-1?cid=346198&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（5 讲，41 分钟）· [클로드 코드 2탄 — 스킬·서브에이전트로 나만의 AI 팀 만들기](https://www.inflearn.com/course/claude-code-part-2-b?cid=346492&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（5 讲，32 分钟）· [바이브 코딩 1인 서비스 출시](https://www.inflearn.com/course/launching-a-one-pers?cid=346549&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（9 讲，67 分钟 — 2027-01-02 上线）
- **Udemy** — [Claude Code in Practice: From Setup to Daily Automation](https://www.udemy.com/course/claude-code-in-practice/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（英语，5 讲）· [클로드 코드 완전 입문](https://www.udemy.com/course/claude-code-beginner-automation/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（韩语，5 讲）· [클로드 코드 2탄](https://www.udemy.com/course/claude-code-skills-subagents/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（韩语，5 讲）
- **Claude Code 大师课** — 17 章、测验、练习场、结业证书（[仓库](https://github.com/lsszz2100/claude-code-master-class)）
- **AI 安全** — 既是教材也是靶场的 VibeHacking（[仓库](https://github.com/lsszz2100/VibeHacking)）
- **Agent Skills** — 触发率评估 skilltrigger，上下文重量 skillweight（[仓库](https://github.com/lsszz2100/skilltrigger)）
- **课程与图书** — [vibecodingschool.cloud](https://vibecodingschool.cloud)

## 电子书

WikiDocs 的书籍可免费在线阅读；电子书（PDF·EPUB）在 WikiDocs、Yes24 与 Kyobo 销售。《피클 100배 활용하기》由 Upaper 出版。

| 书籍 | 价格 | 购买 |
| --- | ---: | --- |
| 《Claude 기초부터 고급까지 100》 | 9,000원 | [WikiDocs](https://wikidocs.net/book/19729) · [Yes24](https://www.yes24.com/product/goods/203153839) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851) |
| 《GPT & Codex 기초부터 고급까지 100》 | 9,000원 | [WikiDocs](https://wikidocs.net/book/20375) · [Yes24](https://www.yes24.com/product/goods/203153843) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921) |
| 《처음 시작하는 Gemini Omni》 | 9,000원 | [WikiDocs](https://wikidocs.net/book/19471) · [Yes24](https://www.yes24.com/product/goods/203153770) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913) |
| 《Claude Architect 자격증 준비 가이드》 | 8,000원 | [WikiDocs](https://wikidocs.net/book/19518) · [Yes24](https://www.yes24.com/product/goods/203153777) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921) |
| 《n8n AI 자동화 가이드》 | 6,000원 | [WikiDocs](https://wikidocs.net/book/19485) · [Yes24](https://www.yes24.com/product/goods/203153782) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025) |
| 《피클 초급자 자동화 프로젝트: 블로그 편》 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22343) · [Yes24](https://www.yes24.com/product/goods/203153790) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033) |
| 《피클 초급자 자동화 프로젝트: 쇼츠 편》 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22358) · [Yes24](https://www.yes24.com/product/goods/203153793) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050) |
| 《말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩》 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22421) · [Yes24](https://www.yes24.com/product/goods/203297514) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286) |
| 《피클 100배 활용하기: AI 비서 활용법 120》 | ₩5,000 | [Upaper](https://aiinnovationstudio.upaper.kr/content/1234993) · [Yes24](https://www.yes24.com/product/goods/207289548) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013993781) · [Aladin](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=411206053) |

**免费试听：** 13 部 AI 有声书（Claude、GPT & Codex、n8n、Gemini Omni）的 90 秒片段，六种语言，无需注册即可播放 — **[lsszz2100.github.io/audiobooks](https://lsszz2100.github.io/audiobooks/)** · 完整版见 [Gumroad](https://ranker41.gumroad.com/) 和 [itch.io](https://aiinnovationstudio.itch.io/)。

## 技术栈

![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175c2?style=flat-square&logo=dart&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391fe?style=flat-square&logo=powershell&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)

## 其他位置

[网站](https://vibecodingschool.cloud) · [YouTube · 옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) · [LinkedIn](https://www.linkedin.com/in/soulai/) · [Telegram](https://t.me/aiinnovationstudio) · [GitHub Pages](https://lsszz2100.github.io) · [试试 Pickle — 个人 AI 助手](https://pickle.com/i/DTPK7SW3)

<sub>欢迎在开发者教育、AI 工具和韩语技术内容方面合作。合作联系：**founder@vibecodingschool.cloud** 或上述仓库的 GitHub Issue。</sub>
