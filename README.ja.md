<div align="center">

# イ・サンソン (Sangseon Lee)

**AI セキュリティ・AI バイブコーディング・AI 自動化の講師 · 技術書著者 · 小さく役に立つツールを作る人**

<sub>プログラミング・IT 教育 13 年 · Google Play アプリ 79 本 · Roblox ゲーム 19 本公開 · Udemy 2 本・Inflearn 3 本のコース · 技術書 8 冊 · Telegram 4,100 人のコミュニティ</sub>

![公開リポジトリ](https://img.shields.io/badge/open--source_repos-40-1f6feb?style=flat-square)
![スター](https://img.shields.io/badge/stars-435-1f6feb?style=flat-square)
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

## 新着 · 2027年1月

**[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** — CCAR-F 学習ガイドの練習問題 50 問が、ブラウザですぐ開けるインタラクティブなクイズになりました。練習モードは回答したその場で正解・解説と復習チャプターのリンクを表示し、試験モードは 1 問 2 分のタイマー、見直しフラグ、問題パレット、一括採点を加えます。結果画面はドメイン別の正答率と間違えた問題をまとめます。インストールもネットワークも不要な単一ファイル `docs/quiz.html` を Markdown 原本から `tools/build_quiz.py` で生成し、テスト 21 件で検証します。

[**練習クイズを開く →**](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)

```bash
python3 tools/build_quiz.py           # rebuild docs/quiz.html + docs/quiz-data.json from Ch.26
python3 tools/build_quiz.py --check   # fail if committed output is stale
python3 -m unittest discover -s tests # 21 tests
```

| 新しいリリース | 内容 |
| --- | --- |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | CCAR-F 学習ガイドと 50 問のインタラクティブクイズ（`docs/quiz.html`、オフライン）：即時解説の練習モード、タイマー・見直しフラグ・問題パレット付きの試験モード、ドメイン別正答率、間違いノート。Markdown 原本から `tools/build_quiz.py` で生成、テスト 21 件。 |
| **[skillweight](https://github.com/lsszz2100/skillweight)** | Agent Skills のコンテキスト重量：仕様チェック、起動・本文・参照トークン推定（`Refs`）、説明と本文の重なりチェック、未参照ファイルのチェック、ベースラインスナップショットのゲート（`--baseline`、`--max-growth`）、GitHub コードスキャン用 SARIF 2.1.0 レポート（`--sarif`）。依存なし、テスト 117 件、Python 3.9–3.13 の CI。 |
| **[skilltrigger](https://github.com/lsszz2100/skilltrigger)** | Agent Skills のトリガー率評価。依存なし、テスト 84 件、Python 3.9–3.13 の CI。`--jobs N` の並行実行、`--save`・`--compare` の基準比較、CI 出力（`--md` の Markdown レポート、`--badge` の shields.io エンドポイントバッジ）、`--suggest` の説明診断（発火しないクエリにない単語・誤発火クエリと重なる単語・繰り返された単語）。 |
| **[research-brief-kit](https://github.com/lsszz2100/research-brief-kit)** | コマンド 1 行で出典を追跡できる韓国語の市場調査ブリーフ（Markdown＋任意で MP3 ナレーション）を You.com Search・Nimble Search/Extract・Murf TTS で作ります。抽出型なので引用が作り話にならず、`--max-per-domain`・`--exclude-domain`・`--diff` のマニフェスト比較があります。テスト 38 件。 |
| **[release-scope](https://github.com/lsszz2100/release-scope)** | 公開前にステージ済みの Git 変更 — コミット範囲は `--range`、`HEAD` の全ファイルは `--all` — から認証情報パターンと個人情報を、一致値を出力せずに検査します。`--install-hook` のコミット前フック、テスト 34 件。 |
| **[agentspend](https://github.com/lsszz2100/agentspend)** | ローカルログだけで Claude Code・Codex CLI のトークン使用量を表示します：週・月集計、前期間との比較、CSV 書き出しに対応。 |
| **[autolog](https://github.com/lsszz2100/autolog)** | Windows 向け韓国語ブログ作成アシスタント：AI 下書き、カバーサムネイル、予約投稿。 |
| **[claude-code-master-class](https://github.com/lsszz2100/claude-code-master-class)** | インストールからコンテキストエンジニアリングまで 17 章、クイズとプレイグラウンド付きの韓国語講座。 |
| **[grok-builders-kit](https://github.com/lsszz2100/grok-builders-kit)** | Grok API 用の依存なし Python ツールキット：ストリーミング、スキーマ保証 JSON、リアルタイムのウェブ・X 検索、画像理解（`--image`）、CLI、MCP サーバー。 |
| **[nunchi-agent](https://github.com/lsszz2100/nunchi-agent)** | LangChain Deep Agents ベースの補助金・コンテスト資格アシスタント：ルールゲート、原文引用の検証、承認後のメール、正解セット評価、CSV・JSON・iCalendar エクスポート（テスト 75 件、CI）。 |

<sub>すべてのツールに英語・韓国語・日本語・中国語のドキュメントがあります。</sub>

## 最近の実績

| | |
| --- | --- |
| **Claude-architect-Certification · 練習クイズ** | Ch.26 の練習問題 50 問をインタラクティブクイズ（`docs/quiz.html`、単一ファイル・オフライン）に：練習モードは即時解説とチャプターリンク、試験モードは 1 問 2 分のタイマー・見直しフラグ・問題パレット、合格ライン 720 点に対するドメイン別正答率、間違いノートと再開。`tools/build_quiz.py` が Markdown 原本から生成（`--check` で最新性を検査）、テスト 21 件。 |
| **skilltrigger v0.5.0** | `--suggest` の説明診断：発火しなかったクエリには説明に出てこないクエリの単語（`missing: repo`）、誤発火したクエリには説明とすでに共有する単語（境界を書く場所）、2 件以上のクエリで繰り返された単語を示します。同じ内容が `--md` の `### Description diagnosis` 節と JSON レポートの `suggestions` オブジェクトに入ります。テスト 84 件、Python 3.9–3.13 の CI 合格。 |
| **skillweight v0.4.0** | `--sarif FILE` が GitHub コードスキャン用の SARIF 2.1.0 ログを書き出します：指摘ごとに結果 1 件（`ruleId`、レベル、メッセージ、`SKILL.md` のパス）、ルール一覧は走査で見つかったコードのみ。`--sarif -` は標準出力。テスト 117 件、Python 3.9–3.13 の CI 合格。 |
| **nunchi-agent · JSON エクスポート** | `GET /export.json` がダッシュボードのフィルター・並び順の結果を構造化 JSON で返します — `exported_at`、`count`、`total`、適用した `filters`、記録ごとの判定・締切（延長検出を反映）・承認状態・引用数。テスト 75 件。 |
| **skilltrigger v0.4.0** | CI 出力：`--md FILE` で Markdown レポート（要約・クエリ表・発火しなかったクエリ、`--compare` 時は基準との差分、`-` なら stdout）、`--badge FILE` で 5 段階の色帯を持つ shields.io エンドポイント JSON バッジ。テスト 71 件、Python 3.9–3.13 の CI 合格。 |
| **research-brief-kit v0.2.0** | 出典フィルタが抽出より先に動作 — `--max-per-domain N` はホストごとの上限、`--exclude-domain LIST` はサブドメインごと除外 — し、`--diff PREV.json` は前回のブリーフと比べて増えた・消えた出典を書き出します。テスト 38 件、Python 3.11–3.12 の CI 合格。 |
| **gyeol · 発表時間の予測** | 発表者ノートから全体・スライド別の話す時間を見積もり、目標時間と比べます。4 言語のドキュメント。 |
| **Nuri · タスク履歴の検索** | 保存されたタスクを検索し、状態で絞り込み、今週の活動要約を表示します。 |
| **skillweight v0.3.0** | オンデマンドで読む参照ファイルの重さ（`Refs` 列）、本文の重複（`W055`）・未参照ファイル（`W056`）のチェック、スキルを除外する `--ignore GLOB`。テスト 108 件、Python 3.9–3.13 の CI 合格。 |
| **release-scope v0.3.0** | `--range A..B` でブランチ・PR の変更ファイルを末尾コミットのツリーから検査、`--all` で `HEAD` の追跡ファイル全体を検査、`--install-hook` のコミット前フック。テスト 34 件。 |
| **kshorts-studio · Hook Doctor** | 台本エディターが最初の文・好奇心・具体性・分量・息継ぎ・行動喚起の 6 項目でフックを点数と S–D 評価で診断し、要点のヒントを出します。4 言語のドキュメント更新。 |
| **agentspend v0.2.0** | Claude Code・Codex CLI のトークン使用量を週・月集計（`--by week\|month`）、前期間比較（`--compare`）、CSV 書き出し（`--csv`）。 |
| **コース** | Udemy に韓国語・英語の 5 講「Claude Code」コース 2 本、Inflearn に韓国語コース 3 本 — 5 講の入門、5 講のスキル・サブエージェント編、2027-01-02 公開の 9 講「バイブコーディングで 1 人サービスを出す」。 |
| **Google Play** | 2 アカウント合計 79 本のアプリが公開中 — Flutter・Kotlin・Godot、AdMob 収益化とストア掲載まで自前で。 |
| **Roblox** | 19 本のゲームを公開 — 無料プレイに少額の Robux パス。 |
| **スポンサー・クレジット** | Sentry OSS Sponsored Business · Neon $250 AI Gateway クレジット + extended Free プラン · Reducto 15,000 クレジット · ElevenLabs Voice Library · Cartesia 音声クローン。 |
| **メディア** | Startup Daily —「AI コーディングエージェントで 9 日間にモバイルゲーム 35 本を制作」。 |
| **kshorts-studio** | プロジェクトライブラリに状態（完了・予約・公開済み）・長さフィルター、合計の要約、CSV 書き出しを追加 — GitHub Actions CI が機能テスト 462 項目を Node 20・22 で通過。 |
| **grok-builders-kit v0.4.0** | `grok-4.7` の画像理解：`grok-kit ask --image shot.png --image-detail high`（ローカルファイル → base64 データ URL、JPEG・PNG・WebP・ICO、25 MiB）。既定ホストを `api.grok.com`（2026-12-17 からの Grok API の新しいホーム、`api.x.ai` も引き続き利用可）に変更し、`GROK_API_KEY` のフォールバックにも対応。テスト 145 件。 |
| **nunchi-agent** | 締切カレンダーのエクスポート：`GET /export.ics` はダッシュボードの判定・検索・締切・並び替えフィルターをそのまま適用し、これから迎える締切ごとに終日 iCalendar 予定を 1 件ずつ生成します。沈黙処理の記録と過ぎた締切は除き、検出した締切延長を反映し、前日リマインダー付き。個別記録は `/d/<run_key>/calendar.ics`。テスト 67 件。 |
| **skilltrigger v0.3.0** | `--jobs N` で実際のエージェントへのクエリを並行実行しつつ、レポート順はクエリファイルのまま（demo エージェントは不変、JSON に `jobs` を記録）。テスト 59 件、並行実行を確かめるバリアテストを含む。 |

## 代表的なオープンソース

| リポジトリ | ★ | 内容 |
| --- | ---: | --- |
| **[VibeHacking](https://github.com/lsszz2100/VibeHacking)** | 107 | AI 時代の実践セキュリティ課程：75 セクション、526 章、4,375 問のブラウザ端末 CTF ウォーゲーム。 |
| **[kshorts-studio](https://github.com/lsszz2100/kshorts-studio)** | 77 | お題 1 行から韓国語 9:16 ショートを完成させる Windows スタジオ — 台本、音声、場面画像、字幕、BGM、予約投稿まで。無料エンジンで API キー不要。プロジェクトライブラリは状態（完了・予約・公開済み）と長さで絞り込み、件数と合計時間の要約と CSV 書き出しに対応。CI が機能テスト 462 項目を実行します。 |
| **[Claude_100](https://github.com/lsszz2100/Claude_100)** | 69 | Claude Code の 100 ステップ課程 — 初回インストールからコンテキストエンジニアリングとエージェントハーネスまで。 |
| **[Codex_King](https://github.com/lsszz2100/Codex_King)** | 52 | ターミナルを一度も開いたことのない人のための Codex 実習ガイド。 |
| **[Claude-architect-Certification](https://github.com/lsszz2100/Claude-architect-Certification)** | 44 | Claude architect 認定試験のガイドと練習問題、50 問のインタラクティブクイズ付き（[開く](https://lsszz2100.github.io/Claude-architect-Certification/quiz.html)）。 |
| **[gyeol](https://github.com/lsszz2100/gyeol)** | 22 | 韓国語デッキのための AI プレゼンテーションスタジオ — 調査済みスライド、発表原稿、216 テーマ、PPTX/PDF/HTML/MP4 書き出し。 |
| **[Nuri](https://github.com/lsszz2100/Nuri)** | 18 | AI ブラウザ：ページ読解、要約、並べて比べる回答。 |
| **[n8n_Auto_Guide](https://github.com/lsszz2100/n8n_Auto_Guide)** | 17 | 非開発者のための n8n 自動化レシピ。 |

## これまでに作ったもの

| | |
| --- | --- |
| **Google Play アプリ 79 本** | 企画から公開・保守まで一貫 — Flutter・Kotlin・Godot、AdMob 収益化とストア掲載も自前で。 |
| **Roblox ゲーム 19 本** | 少額 Robux パス付きの無料プレイ作品、日次パイプラインで制作・更新。 |
| **Telegram 登録者 4,100 人** | [@aiinnovationstudio](https://t.me/aiinnovationstudio)、毎日 AI ツールとオープンソースを届けるチャンネル。 |
| **動画コース 5 本** | Udemy 2 本（*Claude Code in Practice* 英語、*클로드 코드 완전 입문* 韓国語）と Inflearn 3 本 — 41 分・32 分・67 分、各講に教材と演習付き。リンクは下の「執筆と講義」。 |
| **YouTube** | [옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) — 1 分に 1 つ、小学生から高齢者までの韓国語 AI 解説。 |
| **LinkedIn フォロワー 6,700+** | 実務者向けの AI 活用開発の記事（[in/soulai](https://www.linkedin.com/in/soulai/)）。 |
| **技術書 8 冊** | WikiDocs — 『GPT & Codex 100』『Claude 100』、ショート制作とアプリ開発のシリーズ。 |

## 執筆と講義

プログラミング・IT・入試指導を 13 年。最近は最後まで聴ける非同期講座を作っています。締切のある初学者を前提に書くので、上のリポジトリもアーキテクチャではなくインストールから始まります。

- **Inflearn**（韓国語）— [클로드 코드 완전 입문 — 설치부터 첫 자동화까지](https://www.inflearn.com/course/a-complete-beginners-1?cid=346198&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（5 講・41 分）・[클로드 코드 2탄 — 스킬·서브에이전트로 나만의 AI 팀 만들기](https://www.inflearn.com/course/claude-code-part-2-b?cid=346492&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（5 講・32 分）・[バイブコーディングで 1 人サービスを出す](https://www.inflearn.com/course/launching-a-one-pers?cid=346549&utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（9 講・67 分 — 2027-01-02 公開）
- **Udemy** — [Claude Code in Practice: From Setup to Daily Automation](https://www.udemy.com/course/claude-code-in-practice/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（英語・5 講）・[클로드 코드 완전 입문](https://www.udemy.com/course/claude-code-beginner-automation/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（韓国語・5 講）・[클로드 코드 2탄](https://www.udemy.com/course/claude-code-skills-subagents/?utm_source=github&utm_medium=profile_readme&utm_campaign=course_hub_0102)（韓国語・5 講）
- **Claude Code マスタークラス** — 17 章、クイズ、プレイグラウンド、修了証（[リポジトリ](https://github.com/lsszz2100/claude-code-master-class)）
- **AI セキュリティ** — 教材とウォーゲームの VibeHacking（[リポジトリ](https://github.com/lsszz2100/VibeHacking)）
- **Agent Skills** — トリガー評価の skilltrigger、コンテキスト重量の skillweight（[リポジトリ](https://github.com/lsszz2100/skilltrigger)）
- **講座と書籍** — [vibecodingschool.cloud](https://vibecodingschool.cloud)

## 電子書籍

WikiDocs の書籍は本文を無料で読めます。電子書籍（PDF・EPUB）は WikiDocs・Yes24・Kyobo（教保文庫）で販売しています。『피클 100배 활용하기』は Upaper 出版です。

| 書籍 | 価格 | 購入先 |
| --- | ---: | --- |
| 『Claude 기초부터 고급까지 100』 | 9,000원 | [WikiDocs](https://wikidocs.net/book/19729) · [Yes24](https://www.yes24.com/product/goods/203153839) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851) |
| 『GPT & Codex 기초부터 고급까지 100』 | 9,000원 | [WikiDocs](https://wikidocs.net/book/20375) · [Yes24](https://www.yes24.com/product/goods/203153843) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921) |
| 『처음 시작하는 Gemini Omni』 | 9,000원 | [WikiDocs](https://wikidocs.net/book/19471) · [Yes24](https://www.yes24.com/product/goods/203153770) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913) |
| 『Claude Architect 자격증 준비 가이드』 | 8,000원 | [WikiDocs](https://wikidocs.net/book/19518) · [Yes24](https://www.yes24.com/product/goods/203153777) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921) |
| 『n8n AI 자동화 가이드』 | 6,000원 | [WikiDocs](https://wikidocs.net/book/19485) · [Yes24](https://www.yes24.com/product/goods/203153782) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025) |
| 『피클 초급자 자동화 프로젝트: 블로그 편』 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22343) · [Yes24](https://www.yes24.com/product/goods/203153790) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033) |
| 『피클 초급자 자동화 프로젝트: 쇼츠 편』 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22358) · [Yes24](https://www.yes24.com/product/goods/203153793) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050) |
| 『말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩』 | 6,000원 | [WikiDocs](https://wikidocs.net/book/22421) · [Yes24](https://www.yes24.com/product/goods/203297514) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286) |
| 『피클 100배 활용하기: AI 비서 활용법 120』 | ₩5,000 | [Upaper](https://aiinnovationstudio.upaper.kr/content/1234993) · [Yes24](https://www.yes24.com/product/goods/207289548) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013993781) · [Aladin](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=411206053) |

**無料試聴:** AI オーディオブック 13 タイトル（Claude、GPT & Codex、n8n、Gemini Omni）の 90 秒サンプルを 6 言語で、登録なしで再生できます — **[lsszz2100.github.io/audiobooks](https://lsszz2100.github.io/audiobooks/)** · 全編は [Gumroad](https://ranker41.gumroad.com/)・[itch.io](https://aiinnovationstudio.itch.io/)。

## スタック

![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175c2?style=flat-square&logo=dart&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391fe?style=flat-square&logo=powershell&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)

## ほか

[ウェブサイト](https://vibecodingschool.cloud) · [YouTube · 옆집 AI 형 Official](https://www.youtube.com/@nextdoor_ai_hyung) · [LinkedIn](https://www.linkedin.com/in/soulai/) · [Telegram](https://t.me/aiinnovationstudio) · [GitHub Pages](https://lsszz2100.github.io) · [Pickle を試す — パーソナル AI アシスタント](https://pickle.com/i/DTPK7SW3)

<sub>開発者教育、AI ツール、韓国語の技術コンテンツでの協業を歓迎します。パートナーシップ：**founder@vibecodingschool.cloud** または上のリポジトリの GitHub Issue まで。</sub>
