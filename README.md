<div align="center">

# Sangseon Lee

**AI Security, AI Vibe Coding, and AI Automation instructor · technical author · builder of small, useful tools**

<sub>13 years teaching programming and IT · 79 Android apps on Google Play · 19 Roblox games published · 2 Udemy + 3 Inflearn courses · 8 technical books · 4,100-person Telegram community</sub>

![Public repositories](https://img.shields.io/badge/open--source_repos-40-1f6feb?style=flat-square)
![Stars](https://img.shields.io/badge/stars-435-1f6feb?style=flat-square)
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

## New · January 2027

**[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** — the CCAR-F study guide's 50 practice questions are now an interactive quiz that opens in the browser. Practice mode grades each answer on the spot with the explanation and a link to the review chapter; exam mode adds a 2-minute timer per question, flag-for-review, a question palette and one graded submission; the result screen breaks accuracy down by domain and lists every missed question. One self-contained `docs/quiz.html` — no install, no network — generated from the Markdown source by `tools/build_quiz.py`, 21 tests.

[**Open the practice quiz →**](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)

```bash
python3 tools/build_quiz.py           # rebuild docs/quiz.html + docs/quiz-data.json from Ch.26
python3 tools/build_quiz.py --check   # fail if committed output is stale
python3 -m unittest discover -s tests # 21 tests
```

| Fresh release | What it does |
| --- | --- |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | CCAR-F study guide with a 50-question interactive quiz (`docs/quiz.html`, offline): practice mode with instant explanations, timed exam mode with flags and a question palette, per-domain accuracy report and a wrong-answer notebook. Generated from the Markdown bank by `tools/build_quiz.py`, 21 tests. |
| **[skillweight](https://github.com/lsszz2100/skillweight)** | Context weight for Agent Skills: spec check, startup / body / reference token estimates (`Refs`), description and body overlap, unreferenced-file check, a baseline snapshot gate (`--baseline`, `--max-growth`), and a SARIF 2.1.0 report for GitHub code scanning (`--sarif`). Zero dependencies, 117 tests, CI on Python 3.9–3.13. |
| **[skilltrigger](https://github.com/lsszz2100/skilltrigger)** | Trigger-rate evaluation for Agent Skills. Zero dependencies, 84 tests, CI on Python 3.9–3.13; `--jobs N` parallel runs, `--save`/`--compare` baselines, CI outputs (`--md` Markdown report, `--badge` shields.io endpoint badge), and `--suggest` description diagnosis (words missing from misses, shared words behind unwanted triggers, words repeated across misses). |
| **[research-brief-kit](https://github.com/lsszz2100/research-brief-kit)** | One command → a sourced Korean market-research brief (Markdown + optional MP3 narration) from You.com Search, Nimble Search/Extract and Murf TTS. Extractive, so no citation is invented; `--max-per-domain`, `--exclude-domain` and `--diff` manifest comparison. 38 tests. |
| **[release-scope](https://github.com/lsszz2100/release-scope)** | Inspects staged Git changes — or a commit range with `--range`, the whole `HEAD` tree with `--all` — for credential patterns and personal data, without printing the matched value. Pre-commit hook via `--install-hook`, 34 tests. |
| **[agentspend](https://github.com/lsszz2100/agentspend)** | Token usage report for Claude Code and Codex CLI from local logs only: weekly and monthly totals, previous-period comparison and CSV export. |
| **[autolog](https://github.com/lsszz2100/autolog)** | Korean blog writing assistant for Windows: AI drafts, cover thumbnails, scheduled publishing. |
| **[claude-code-master-class](https://github.com/lsszz2100/claude-code-master-class)** | Korean course on disk: 17 chapters from install to context engineering, with quizzes and a playground. |
| **[grok-builders-kit](https://github.com/lsszz2100/grok-builders-kit)** | Zero-dependency Python toolkit for the Grok API: streaming, schema-guaranteed JSON, live web/X search, image understanding (`--image`), CLI, MCP server. |
| **[nunchi-agent](https://github.com/lsszz2100/nunchi-agent)** | Grant and competition eligibility agent on LangChain Deep Agents: rule gate, quoted checks, approval-gated email draft, gold-set evaluation, CSV · JSON · iCalendar exports (75 tests, CI). |

<sub>Every tool ships with English, Korean, Japanese and Simplified Chinese documentation.</sub>

## Recent milestones

| | |
| --- | --- |
| **Claude-architect-Certification · practice quiz** | The 50 Ch.26 questions as an interactive quiz (`docs/quiz.html`, single file, offline): practice mode with instant explanation and chapter link, exam mode with a 2-minute-per-question timer, review flags and a question palette, per-domain accuracy report against the 720 pass mark, wrong-answer notebook and resume. `tools/build_quiz.py` builds it from the Markdown bank (`--check` guards drift); 21 tests. |
| **skilltrigger v0.5.0** | Description diagnosis with `--suggest`: for each missed trigger the query words the description never says (`missing: repo`), for each unwanted trigger the words the description already shares (where a boundary belongs), and words repeated across two or more misses. The same `### Description diagnosis` section lands in `--md` and a `suggestions` object in the JSON report. 84 tests, CI green on Python 3.9–3.13. |
| **skillweight v0.4.0** | `--sarif FILE` writes a SARIF 2.1.0 log for GitHub code scanning: one result per finding (`ruleId`, level, message, `SKILL.md` path) and a rules block limited to the codes the scan reported; `--sarif -` prints it to stdout. 117 tests, CI green on Python 3.9–3.13. |
| **nunchi-agent · JSON export** | `GET /export.json` returns the dashboard's filtered, sorted rows as structured JSON — `exported_at`, `count`, `total`, active `filters`, and per-run decision, deadline (after a detected extension), approval status and quote counts. 75 tests. |
| **skilltrigger v0.4.0** | CI outputs: `--md FILE` writes a Markdown report (summary, query table, misses, baseline delta with `--compare`; `-` for stdout) and `--badge FILE` writes a shields.io endpoint JSON badge with five color bands. 71 tests, CI green on Python 3.9–3.13. |
| **research-brief-kit v0.2.0** | Source filters run before extraction — `--max-per-domain N` caps one host, `--exclude-domain LIST` drops domains with their subdomains — and `--diff PREV.json` adds a "changed since previous brief" section listing new and gone sources. 38 tests, CI green on Python 3.11–3.12. |
| **gyeol · talk-time estimate** | Estimates total and per-slide speaking time from speaker notes and compares the total with your target; docs in four languages. |
| **Nuri · task history search** | Search saved tasks, filter by status and see this week's activity summary. |
| **skillweight v0.3.0** | Reference weight (`Refs` column) for the text files a skill reads on demand, `W055` duplicate-body and `W056` unreferenced-file checks, and `--ignore GLOB` to skip skills. 108 tests, CI green on Python 3.9–3.13. |
| **release-scope v0.3.0** | `--range A..B` reviews a branch or pull request from the end commit's tree, `--all` sweeps every file tracked in `HEAD` before a repo goes public, and `--install-hook` adds a pre-commit hook. 34 tests. |
| **kshorts-studio · Hook Doctor** | The script editor now diagnoses a short's hook on six checks — first sentence, curiosity, specificity, length, breath and call to action — with a score, an S–D grade and the top tip. Docs in four languages updated. |
| **agentspend v0.2.0** | Weekly and monthly totals (`--by week\|month`), previous-period comparison (`--compare`) and CSV export (`--csv`) for Claude Code and Codex CLI token usage. |
| **Courses** | Two 5-lecture "Claude Code" courses on Udemy (Korean, English) and three Korean courses on Inflearn: the 5-lecture intro, a 5-lecture skills & subagents course, and the 9-lecture *Launching a One-Person Service with Vibe Coding* that opened on 2027-01-02. |
| **Google Play** | 79 Android apps live across two accounts — Flutter, Kotlin and Godot titles, with AdMob monetisation and store listings done in-house. |
| **Roblox** | 19 games published, free to play with small Robux passes. |
| **Sponsorships & credits** | Sentry OSS Sponsored Business · Neon $250 AI Gateway credit + extended Free plan · Reducto 15,000 credits · ElevenLabs Voice Library · Cartesia voice clone. |
| **Press** | Startup Daily — "35 mobile games built in 9 days with AI coding agents". |
| **kshorts-studio** | Project library now filters by status (done · scheduled · published) and length, summarizes the visible list and exports CSV — GitHub Actions CI runs the 462-check feature suite on Node 20 and 22. |
| **grok-builders-kit v0.4.0** | Image understanding for `grok-4.7`: `grok-kit ask --image shot.png --image-detail high` (local file → base64 data URL, JPEG/PNG/WebP/ICO, 25 MiB). Default host is now `api.grok.com` (the Grok API's home since 2026-12-17; `api.x.ai` still accepted) and `GROK_API_KEY` works as a fallback key. 145 tests. |
| **nunchi-agent** | Deadline calendar export: `GET /export.ics` follows the dashboard's decision, search, due and sort filters and writes one all-day iCalendar event per upcoming deadline — silent runs and past deadlines skipped, detected extensions honoured, a reminder one day before. Single runs export from `/d/<run_key>/calendar.ics`. 67 tests. |
| **skilltrigger v0.3.0** | `--jobs N` runs real-agent queries in parallel while the report keeps query-file order (demo agent unchanged, JSON records `jobs`). 59 tests, including a barrier test that proves queries overlap. |

## Featured open source

| Repository | ★ | What it is |
| --- | ---: | --- |
| **[VibeHacking](https://github.com/lsszz2100/VibeHacking)** | 107 | Practical AI-era security curriculum: 75 sections, 526 chapters, and a browser terminal CTF wargame with 4,375 challenges. |
| **[kshorts-studio](https://github.com/lsszz2100/kshorts-studio)** | 77 | Windows studio that turns one topic line into a finished Korean 9:16 short — script, voice-over, scene images, subtitles and BGM, then uploads on a schedule. Runs on free engines with no API keys. The project library filters by status (done · scheduled · published) and length, summarizes the visible list and exports CSV; CI runs 462 feature checks. |
| **[Claude_100](https://github.com/lsszz2100/Claude_100)** | 69 | 100-step curriculum for Claude Code, from first install to context engineering and agent harnesses. |
| **[Codex_King](https://github.com/lsszz2100/Codex_King)** | 52 | Hands-on Codex guide built for people who have never opened a terminal. |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | 44 | Study guide and practice set for the Claude architect certification, with a 50-question interactive quiz web app ([open](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)). |
| **[gyeol](https://github.com/lsszz2100/gyeol)** | 22 | AI presentation studio for Korean decks — researched slides, speaker scripts, 216 themes, PPTX/PDF/HTML/MP4 export. |
| **[Nuri](https://github.com/lsszz2100/Nuri)** | 18 | AI browser: page reading, summarisation, and side-by-side answers. |
| **[n8n_Auto_Guide](https://github.com/lsszz2100/n8n_Auto_Guide)** | 17 | Automation recipes for n8n, written for non-developers. |

## What I've shipped

| | |
| --- | --- |
| **79** Android apps on Google Play | Built, published, and maintained end to end — Flutter, Kotlin, and Godot titles, with AdMob monetisation and store listing work done in-house. |
| **19** Roblox games | Free-to-play experiences with small Robux passes, built and updated in a daily pipeline. |
| **4,100** Telegram subscribers | [@aiinnovationstudio](https://t.me/aiinnovationstudio), a daily AI tooling and open-source channel. |
| **5** video courses | Two on Udemy (*Claude Code in Practice*, English; *클로드 코드 완전 입문*, Korean) and three on Inflearn — 41, 32 and 67 minutes, each with lesson handouts. Links below. |
| **YouTube** | [옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) — AI explained in one minute per video, in Korean, for everyone from primary school to retirees. |
| **6,700+** LinkedIn followers | Writing on AI-assisted development for a practitioner audience ([in/soulai](https://www.linkedin.com/in/soulai/)). |
| **8** technical books | Published on WikiDocs — *GPT & Codex 100*, *Claude 100*, and companion volumes on shorts production and app building. |

## Writing and teaching

I teach programming, IT, and admissions preparation — 13 years in classrooms and, more recently, in asynchronous courses that people finish. Everything I publish is written for a beginner who has a real deadline, which is why the repos above start at installation rather than at architecture.

- **Inflearn** (Korean) — [클로드 코드 완전 입문 — 설치부터 첫 자동화까지](https://www.inflearn.com/course/a-complete-beginners-1?cid=346198&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (5 lectures, 41 min) · [클로드 코드 2탄 — 스킬·서브에이전트로 나만의 AI 팀 만들기](https://www.inflearn.com/course/claude-code-part-2-b?cid=346492&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (5 lectures, 32 min) · [바이브 코딩 1인 서비스 출시](https://www.inflearn.com/course/launching-a-one-pers?cid=346549&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (9 lectures, 67 min — landed 2027-01-02)
- **Udemy** — [Claude Code in Practice: From Setup to Daily Automation](https://www.udemy.com/course/claude-code-in-practice/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (English, 5 lectures) · [클로드 코드 완전 입문](https://www.udemy.com/course/claude-code-beginner-automation/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (Korean, 5 lectures) · [클로드 코드 2탄](https://www.udemy.com/course/claude-code-skills-subagents/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (Korean, 5 lectures)
- **Claude Code master class** — 17 chapters, quizzes, a playground, and a certificate path ([repo](https://github.com/lsszz2100/claude-code-master-class))
- **AI security** — VibeHacking, used as lecture material and as a wargame ([repo](https://github.com/lsszz2100/VibeHacking))
- **Agent Skills** — skilltrigger for trigger-rate evals and skillweight for context weight ([repos](https://github.com/lsszz2100/skilltrigger))
- **Courses and books** — [vibecodingschool.cloud](https://vibecodingschool.cloud)

## Books

The WikiDocs titles are free to read online; the e-book (PDF & EPUB) is sold on WikiDocs, Yes24 and Kyobo. *Pickle 100x* is published through Upaper and also sold on Yes24 and Kyobo.

| Book | Price | Where to buy |
| --- | ---: | --- |
| *Claude: From Beginner to Advanced in 100 Lessons* | ₩9,000 | [WikiDocs](https://wikidocs.net/book/19729) · [Yes24](https://www.yes24.com/product/goods/203153839) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851) |
| *GPT & Codex: From Beginner to Advanced in 100 Lessons* | ₩9,000 | [WikiDocs](https://wikidocs.net/book/20375) · [Yes24](https://www.yes24.com/product/goods/203153843) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921) |
| *Getting Started with Gemini Omni* | ₩9,000 | [WikiDocs](https://wikidocs.net/book/19471) · [Yes24](https://www.yes24.com/product/goods/203153770) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913) |
| *Claude Architect Certification Study Guide* | ₩8,000 | [WikiDocs](https://wikidocs.net/book/19518) · [Yes24](https://www.yes24.com/product/goods/203153777) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921) |
| *n8n AI Automation Guide* | ₩6,000 | [WikiDocs](https://wikidocs.net/book/19485) · [Yes24](https://www.yes24.com/product/goods/203153782) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025) |
| *Pickle Beginner Automation Project: Blog Edition* | ₩6,000 | [WikiDocs](https://wikidocs.net/book/22343) · [Yes24](https://www.yes24.com/product/goods/203153790) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033) |
| *Pickle Beginner Automation Project: Shorts Edition* | ₩6,000 | [WikiDocs](https://wikidocs.net/book/22358) · [Yes24](https://www.yes24.com/product/goods/203153793) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050) |
| *Android Apps by Talking: Vibe Coding with Google AI Studio* | ₩6,000 | [WikiDocs](https://wikidocs.net/book/22421) · [Yes24](https://www.yes24.com/product/goods/203297514) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286) |
| *Pickle 100x: 120 Ways to Use Your AI Assistant* (Upaper) | ₩5,000 | [Upaper](https://aiinnovationstudio.upaper.kr/content/1234993) · [Yes24](https://www.yes24.com/product/goods/207289548) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013993781) · [Aladin](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=411206053) |

**Free previews:** 90-second samples of 13 AI audiobooks (Claude, GPT & Codex, n8n, Gemini Omni) in six languages — no sign-up: **[lsszz2100.github.io/audiobooks](https://lsszz2100.github.io/audiobooks/)** · full titles on [Gumroad](https://ranker41.gumroad.com/) and [itch.io](https://aiinnovationstudio.itch.io/).

## Stack

![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175c2?style=flat-square&logo=dart&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391fe?style=flat-square&logo=powershell&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)

## Elsewhere

[Website](https://vibecodingschool.cloud) · [YouTube · 옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) · [LinkedIn](https://www.linkedin.com/in/soulai/) · [Telegram](https://t.me/aiinnovationstudio) · [GitHub Pages](https://lsszz2100.github.io) · [Try Pickle — personal AI assistant](https://pickle.com/i/DTPK7SW3)

<sub>Open to collaboration on developer education, AI tooling, and Korean-language technical content. For partnerships: **founder@vibecodingschool.cloud** — or open a GitHub issue on any repository above.</sub>
