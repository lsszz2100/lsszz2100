<div align="center">

# 이상선 (Sangseon Lee)

**AI 보안 · AI 바이브 코딩 · AI 자동화 강사 · 저술가 · 작고 쓸모 있는 도구를 만드는 사람**

<sub>프로그래밍·IT 교육 13년 · Google Play 앱 79종 · 로블록스 게임 19종 공개 · 유데미 2개·인프런 3개 강의 · 기술서 8권 · 텔레그램 4,100명 커뮤니티</sub>

![공개 저장소](https://img.shields.io/badge/open--source_repos-40-1f6feb?style=flat-square)
![스타](https://img.shields.io/badge/stars-435-1f6feb?style=flat-square)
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

## 새 소식 · 2027년 1월

**[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** — CCAR-F 학습서의 연습 문제 50선이 브라우저에서 바로 여는 인터랙티브 퀴즈가 되었습니다. 연습 모드는 답을 고르는 즉시 정답·해설과 복습 챕터 링크를 보여 주고, 시험 모드는 문항당 2분 타이머·검토 표시·문제 번호판·일괄 제출 채점을 더합니다. 결과 화면은 도메인별 정답률과 틀린 문제를 정리합니다. 설치·네트워크 없이 도는 파일 하나 `docs/quiz.html`을 Markdown 원본에서 `tools/build_quiz.py`로 만들고, 테스트 21개로 검증합니다.

[**연습 퀴즈 열기 →**](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)

```bash
python3 tools/build_quiz.py           # rebuild docs/quiz.html + docs/quiz-data.json from Ch.26
python3 tools/build_quiz.py --check   # fail if committed output is stale
python3 -m unittest discover -s tests # 21 tests
```

| 최신 릴리스 | 무엇을 하나요 |
| --- | --- |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | CCAR-F 학습서와 50문항 인터랙티브 퀴즈(`docs/quiz.html`, 오프라인): 즉시 해설이 나오는 연습 모드, 타이머·검토 표시·번호판이 있는 시험 모드, 도메인별 정답률, 오답 노트. Markdown 원본에서 `tools/build_quiz.py`로 생성, 테스트 21개. |
| **[skillweight](https://github.com/lsszz2100/skillweight)** | Agent Skills 컨텍스트 무게: 규격 검사, 시작·본문·참조 토큰 추정(`Refs`), 설명·본문 겹침 검사, 미참조 파일 검사, 기준선 스냅샷 관문(`--baseline`, `--max-growth`), GitHub 코드 스캐닝용 SARIF 2.1.0 보고서(`--sarif`). 의존성 없음, 테스트 117개, Python 3.9–3.13 CI. |
| **[skilltrigger](https://github.com/lsszz2100/skilltrigger)** | Agent Skills 트리거율 평가. 의존성 없음, 테스트 84개, Python 3.9–3.13 CI. `--jobs N` 병렬 실행, `--save`·`--compare` 기준선 비교, CI 출력(`--md` 마크다운 보고서, `--badge` shields.io 엔드포인트 배지), `--suggest` 설명 진단(못 켜진 질의에 빠진 단어·엉뚱하게 켜진 질의와 겹친 단어·반복 단어). |
| **[research-brief-kit](https://github.com/lsszz2100/research-brief-kit)** | 명령 하나로 출처를 추적할 수 있는 한국어 시장조사 브리핑(Markdown + 선택 MP3 내레이션)을 You.com Search·Nimble Search/Extract·Murf TTS로 만듭니다. 추출형이라 인용이 지어지지 않으며 `--max-per-domain`·`--exclude-domain`·`--diff` 매니페스트 비교가 있습니다. 테스트 38개. |
| **[release-scope](https://github.com/lsszz2100/release-scope)** | 배포 전 스테이징된 Git 변경 — 커밋 범위는 `--range`, `HEAD` 전체 트리는 `--all` — 에서 자격증명 패턴과 개인정보를, 일치값을 출력하지 않고 검사합니다. `--install-hook` 커밋 전 훅, 테스트 34개. |
| **[agentspend](https://github.com/lsszz2100/agentspend)** | 로컬 로그만으로 Claude Code·Codex CLI의 토큰 사용량을 보여 줍니다: 주·월 집계, 직전 기간 비교, CSV 내보내기. |
| **[autolog](https://github.com/lsszz2100/autolog)** | Windows용 한국어 블로그 작성 보조: AI 초안, 커버 썸네일, 예약 발행. |
| **[claude-code-master-class](https://github.com/lsszz2100/claude-code-master-class)** | 설치부터 컨텍스트 엔지니어링까지 17챕터, 퀴즈와 놀이터가 있는 한국어 강의. |
| **[grok-builders-kit](https://github.com/lsszz2100/grok-builders-kit)** | Grok API용 의존성 없는 Python 툴킷: 스트리밍, 스키마 보장 JSON, 실시간 웹·X 검색, 이미지 이해(`--image`), CLI, MCP 서버. |
| **[nunchi-agent](https://github.com/lsszz2100/nunchi-agent)** | LangChain Deep Agents 기반 지원사업·공모전 자격 판정 비서: 규칙 관문, 원문 인용 검증, 승인 후 메일, 정답셋 평가, CSV·JSON·iCalendar 내보내기(테스트 75개, CI). |

<sub>모든 도구에 영어·한국어·일본어·중국어 문서가 있습니다.</sub>

## 최근 성과

| | |
| --- | --- |
| **Claude-architect-Certification · 연습 퀴즈** | Ch.26 연습 문제 50선을 인터랙티브 퀴즈(`docs/quiz.html`, 단일 파일·오프라인)로: 연습 모드 즉시 해설·챕터 링크, 시험 모드 문항당 2분 타이머·검토 표시·문제 번호판, 합격선 720점 기준 도메인별 정답률, 오답 노트·이어서 풀기. `tools/build_quiz.py`가 Markdown 원본에서 생성(`--check`로 최신성 검사), 테스트 21개. |
| **skilltrigger v0.5.0** | `--suggest` 설명 진단: 못 켜진 질의에는 설명에 없는 질의 단어(`missing: repo`), 엉뚱하게 켜진 질의에는 설명과 이미 겹치는 단어(경계를 적을 자리), 두 질의 이상에서 반복된 단어를 보여 줍니다. 같은 내용이 `--md`의 `### Description diagnosis` 절과 JSON 보고서 `suggestions` 객체에 들어갑니다. 테스트 84개, Python 3.9–3.13 CI 통과. |
| **skillweight v0.4.0** | `--sarif FILE`이 GitHub 코드 스캐닝용 SARIF 2.1.0 로그를 씁니다: 발견 사항마다 결과 하나(`ruleId`, 등급, 메시지, `SKILL.md` 경로), 규칙 목록은 이번 스캔에서 나온 코드만. `--sarif -`은 표준 출력. 테스트 117개, Python 3.9–3.13 CI 통과. |
| **nunchi-agent · JSON 내보내기** | `GET /export.json`이 대시보드의 필터·정렬 결과를 구조화 JSON으로 돌려줍니다 — `exported_at`, `count`, `total`, 적용된 `filters`, 기록마다 판단·마감(연장 감지 반영)·승인 상태·인용 수. 테스트 75개. |
| **skilltrigger v0.4.0** | CI 출력: `--md FILE`로 마크다운 보고서(요약·질의 표·못 켜진 질의, `--compare` 시 기준선 대비 변화, `-`이면 stdout), `--badge FILE`로 5단계 색 구간의 shields.io 엔드포인트 JSON 배지. 테스트 71개, Python 3.9–3.13 CI 통과. |
| **research-brief-kit v0.2.0** | 출처 필터가 발췌보다 먼저 동작 — `--max-per-domain N`은 호스트당 상한, `--exclude-domain LIST`는 하위 도메인까지 제외 — 이고 `--diff PREV.json`은 이전 브리핑과 비교해 새·빠진 출처를 적어 줍니다. 테스트 38개, Python 3.11–3.12 CI 통과. |
| **gyeol · 발표 시간 예측** | 발표자 노트로 전체·장별 말하기 시간을 예상하고 목표 시간과 비교합니다. 4개 국어 문서. |
| **Nuri · 작업 기록 검색** | 저장된 작업을 검색하고 상태로 거르며 이번 주 활동 요약을 보여 줍니다. |
| **skillweight v0.3.0** | 필요할 때 읽는 참조 파일 무게(`Refs` 열), 본문 중복(`W055`)·미참조 파일(`W056`) 검사, 스킬 건너뛰기 `--ignore GLOB`. 테스트 108개, Python 3.9–3.13 CI 통과. |
| **release-scope v0.3.0** | `--range A..B`로 브랜치·풀 리퀘스트의 바뀐 파일을 끝 커밋 트리에서 검사, `--all`로 `HEAD` 추적 파일 전체 검사, `--install-hook` 커밋 전 훅. 테스트 34개. |
| **kshorts-studio · Hook Doctor** | 대본 편집기에서 첫 문장·호기심·구체성·분량·호흡·행동 유도 6항목으로 훅을 점수와 S–D 등급으로 진단하고 핵심 팁을 제시합니다. 4개 국어 문서 갱신. |
| **agentspend v0.2.0** | Claude Code·Codex CLI 토큰 사용량 주·월 집계(`--by week\|month`), 직전 기간 비교(`--compare`), CSV 내보내기(`--csv`). |
| **강의** | 유데미 「클로드 코드」 5강 2개(한국어·영어) 라이브, 인프런에 한국어 3개 — 5강 입문, 5강 스킬·서브에이전트, 2027-01-02 오픈한 9강 「바이브 코딩 1인 서비스 출시」. |
| **Google Play** | 두 계정 합계 79종 앱 라이브 — Flutter·Kotlin·Godot, AdMob 수익화와 스토어 등록까지 직접. |
| **로블록스** | 19종 게임 공개 — 무료 플레이에 소액 Robux 패스. |
| **스폰서십·크레딧** | Sentry OSS Sponsored Business · Neon $250 AI Gateway 크레딧 + extended Free 플랜 · Reducto 15,000크레딧 · ElevenLabs Voice Library · Cartesia 음성 복제. |
| **언론** | 스타트업데일리 — 「AI 코딩 에이전트로 9일 만에 모바일 게임 35종 제작」. |
| **kshorts-studio** | 프로젝트 보관함에 상태(완료·예약·발행)·길이 필터, 합계 요약, CSV 내보내기 추가 — GitHub Actions CI가 기능 시험 462개를 Node 20·22에서 통과. |
| **grok-builders-kit v0.4.0** | `grok-4.7` 이미지 이해: `grok-kit ask --image shot.png --image-detail high`(로컬 파일 → base64 데이터 URL, JPEG·PNG·WebP·ICO, 25MiB). 기본 호스트를 `api.grok.com`(2026-12-17부터 Grok API의 새 주소, `api.x.ai`도 계속 지원)으로 바꾸고 `GROK_API_KEY` 대체 키를 지원. 테스트 145개. |
| **nunchi-agent** | 마감 캘린더 내보내기: `GET /export.ics`가 대시보드의 판단·검색·마감 임박·정렬 필터를 그대로 따라 다가오는 마감마다 종일 iCalendar 일정 하나씩을 만들어 줍니다. 침묵 처리 기록과 지난 마감은 빼고, 감지된 마감 연장을 반영하며 하루 전 알림이 붙습니다. 개별 기록은 `/d/<run_key>/calendar.ics`. 테스트 67개. |
| **skilltrigger v0.3.0** | `--jobs N`으로 실제 에이전트 질의를 병렬 실행하면서 보고서 순서는 질의 파일 그대로 유지(demo 에이전트는 그대로, JSON에 `jobs` 기록). 테스트 59개, 병렬 실행을 확인하는 배리어 테스트 포함. |

## 대표 오픈소스

| 저장소 | ★ | 무엇인가요 |
| --- | ---: | --- |
| **[VibeHacking](https://github.com/lsszz2100/VibeHacking)** | 107 | AI 시대 실전 보안 커리큘럼: 75섹션, 526챕터, 4,375개 챌린지의 브라우저 터미널 CTF 워게임. |
| **[kshorts-studio](https://github.com/lsszz2100/kshorts-studio)** | 77 | 주제 한 줄로 한국어 9:16 쇼츠를 완성하는 Windows 스튜디오 — 대본, 음성, 장면 이미지, 자막, BGM, 예약 업로드까지. 무료 엔진, API 키 불필요. 프로젝트 보관함에서 상태(완료·예약·발행)와 길이로 거르고, 합계 요약과 CSV 내보내기를 지원하며, CI가 기능 시험 462개를 돌립니다. |
| **[Claude_100](https://github.com/lsszz2100/Claude_100)** | 69 | Claude Code 100단계 커리큘럼 — 첫 설치부터 컨텍스트 엔지니어링과 에이전트 하네스까지. |
| **[Codex_King](https://github.com/lsszz2100/Codex_King)** | 52 | 터미널을 한 번도 열어 본 적 없는 사람을 위한 Codex 실습 가이드. |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | 44 | Claude architect 인증시험 가이드와 연습 문제, 50문항 인터랙티브 퀴즈 웹앱([열기](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)). |
| **[gyeol](https://github.com/lsszz2100/gyeol)** | 22 | 한국어 덱을 위한 AI 프레젠테이션 스튜디오 — 조사된 슬라이드, 발표 스크립트, 216테마, PPTX/PDF/HTML/MP4 내보내기. |
| **[Nuri](https://github.com/lsszz2100/Nuri)** | 18 | AI 브라우저: 페이지 읽기, 요약, 나란히 비교하는 답변. |
| **[n8n_Auto_Guide](https://github.com/lsszz2100/n8n_Auto_Guide)** | 17 | 비개발자를 위한 n8n 자동화 레시피. |

## 지금까지 만든 것

| | |
| --- | --- |
| **Google Play 앱 79종** | 기획부터 출시·유지보수까지 직접 — Flutter·Kotlin·Godot, AdMob 수익화와 스토어 등록까지. |
| **로블록스 게임 19종** | 소액 Robux 패스를 붙인 무료 플레이 게임, 매일 파이프라인으로 제작·갱신. |
| **텔레그램 구독자 4,100명** | [@aiinnovationstudio](https://t.me/aiinnovationstudio), 매일 AI 도구와 오픈소스를 전하는 채널. |
| **영상 강의 5개** | 유데미 2개(*Claude Code in Practice* 영어, *클로드 코드 완전 입문* 한국어), 인프런 3개 — 41분·32분·67분, 강의마다 교안과 실습 과제 포함. 링크는 아래 「저술과 강의」에. |
| **유튜브** | [옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) — 1분에 하나씩, 초등학생부터 어르신까지 위한 한국어 AI 설명. |
| **링크드인 팔로워 6,700+** | 실무자를 위한 AI 활용 개발 글 ([in/soulai](https://www.linkedin.com/in/soulai/)). |
| **기술서 8권** | 위키독스 — 《GPT & Codex 100》, 《Claude 100》, 쇼츠 제작과 앱 만들기 시리즈. |

## 저술과 강의

프로그래밍·IT·입시를 13년 가르쳤고, 요즘은 끝까지 듣는 비동기 강의를 만듭니다. 마감이 있는 초급자를 기준으로 쓰기 때문에 위 저장소들도 아키텍처가 아니라 설치부터 시작합니다.

- **인프런** (한국어) — [클로드 코드 완전 입문 — 설치부터 첫 자동화까지](https://www.inflearn.com/course/a-complete-beginners-1?cid=346198&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (5강, 41분) · [클로드 코드 2탄 — 스킬·서브에이전트로 나만의 AI 팀 만들기](https://www.inflearn.com/course/claude-code-part-2-b?cid=346492&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (5강, 32분) · [바이브 코딩 1인 서비스 출시](https://www.inflearn.com/course/launching-a-one-pers?cid=346549&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (9강, 67분 — 2027-01-02 오픈)
- **유데미** — [Claude Code in Practice: From Setup to Daily Automation](https://www.udemy.com/course/claude-code-in-practice/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (영어, 5강) · [클로드 코드 완전 입문](https://www.udemy.com/course/claude-code-beginner-automation/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (한국어, 5강) · [클로드 코드 2탄](https://www.udemy.com/course/claude-code-skills-subagents/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102) (한국어, 5강)
- **Claude Code 마스터 클래스** — 17챕터, 퀴즈, 놀이터, 수료증 ([저장소](https://github.com/lsszz2100/claude-code-master-class))
- **AI 보안** — 강의 교재이자 워게임인 VibeHacking ([저장소](https://github.com/lsszz2100/VibeHacking))
- **Agent Skills** — 트리거 평가 skilltrigger, 컨텍스트 무게 skillweight ([저장소](https://github.com/lsszz2100/skilltrigger))
- **강의·책** — [vibecodingschool.cloud](https://vibecodingschool.cloud)

## 전자책

위키독스에서 본문을 무료로 읽을 수 있고, 전자책(PDF·EPUB)은 위키독스·예스24·교보문고에서 판매합니다. 《피클 100배 활용하기》는 유페이퍼에서 출간해 유페이퍼·예스24·교보문고에서 판매합니다.

| 책 | 정가 | 구매처 |
| --- | ---: | --- |
| 《Claude 기초부터 고급까지 100》 | 9,000원 | [위키독스](https://wikidocs.net/book/19729) · [예스24](https://www.yes24.com/product/goods/203153839) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851) |
| 《GPT & Codex 기초부터 고급까지 100》 | 9,000원 | [위키독스](https://wikidocs.net/book/20375) · [예스24](https://www.yes24.com/product/goods/203153843) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921) |
| 《처음 시작하는 Gemini Omni》 | 9,000원 | [위키독스](https://wikidocs.net/book/19471) · [예스24](https://www.yes24.com/product/goods/203153770) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913) |
| 《Claude Architect 자격증 준비 가이드》 | 8,000원 | [위키독스](https://wikidocs.net/book/19518) · [예스24](https://www.yes24.com/product/goods/203153777) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921) |
| 《n8n AI 자동화 가이드》 | 6,000원 | [위키독스](https://wikidocs.net/book/19485) · [예스24](https://www.yes24.com/product/goods/203153782) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025) |
| 《피클 초급자 자동화 프로젝트: 블로그 편》 | 6,000원 | [위키독스](https://wikidocs.net/book/22343) · [예스24](https://www.yes24.com/product/goods/203153790) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033) |
| 《피클 초급자 자동화 프로젝트: 쇼츠 편》 | 6,000원 | [위키독스](https://wikidocs.net/book/22358) · [예스24](https://www.yes24.com/product/goods/203153793) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050) |
| 《말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩》 | 6,000원 | [위키독스](https://wikidocs.net/book/22421) · [예스24](https://www.yes24.com/product/goods/203297514) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286) |
| 《피클 100배 활용하기: AI 비서 활용법 120》 | 5,000원 | [유페이퍼](https://aiinnovationstudio.upaper.kr/content/1234993) · [예스24](https://www.yes24.com/product/goods/207289548) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013993781) · [알라딘](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=411206053) |

**무료 미리듣기:** AI 오디오북 13종(Claude, GPT & Codex, n8n, Gemini Omni)의 90초 샘플을 6개 언어로 가입 없이 바로 들어볼 수 있습니다 — **[lsszz2100.github.io/audiobooks](https://lsszz2100.github.io/audiobooks/)** · 전체 음원은 [Gumroad](https://ranker41.gumroad.com/)·[itch.io](https://aiinnovationstudio.itch.io/).

## 기술 스택

![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175c2?style=flat-square&logo=dart&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391fe?style=flat-square&logo=powershell&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)

## 다른 곳에서

[웹사이트](https://vibecodingschool.cloud) · [유튜브 · 옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) · [링크드인](https://www.linkedin.com/in/soulai/) · [텔레그램](https://t.me/aiinnovationstudio) · [GitHub Pages](https://lsszz2100.github.io) · [피클 써보기 — 개인 AI 비서](https://pickle.com/i/DTPK7SW3)

<sub>개발자 교육, AI 도구, 한국어 기술 콘텐츠 협업을 환영합니다. 파트너십: **founder@vibecodingschool.cloud** 또는 위 저장소의 GitHub 이슈.</sub>
