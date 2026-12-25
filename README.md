# paper-idea-archive

査読付き国際学術誌への投稿を前提とした、**論文テーマ選定・オープンデータ検証・検討ログのアーカイブ用リポジトリ**です。  
追加アンケートや独自実験を行わず、**論文調査（PRISMA 2020準拠メタ分析）× 公的オープンデータ × 再現可能な統計解析**のみで論文化できるテーマを厳選・管理します。

---

## リポジトリの3層構造（エコシステム）

1. **基本様式・ルール**  
   [`netch-git/paper-template`](https://github.com/netch-git/paper-template)  
   再現性・データ衛生・API利用・DOI実在確認・AI文体監査・ダブルブラインド対応などの研究憲法とディレクトリ雛形。
2. **論文ネタ探しのアーカイブ・ログ（本リポジトリ）**  
   [`netch-git/paper-idea-archive`](https://github.com/netch-git/paper-idea-archive)  
   テーマ候補の立案、仮説モデル・データソース・先行研究の実在確認、選定ログ、発信（note等）の下書きを蓄積。
3. **各論文ごとの個別リポジトリ（スピンアウト先）**  
   採択・着手決定したテーマは `paper-template` をベースに個別リポジトリを作成して移行する。  
   例：[`netch-git/ai-rhetoric-vs-substance`](https://github.com/netch-git/ai-rhetoric-vs-substance)

---

## テーマ一覧（Index）

| ID | ステータス | 領域 | 仮タイトル（日本語 / 英語） | 主なデータ・手法 | ディレクトリ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `000` | `submitted`（ロールモデル：[`ai-rhetoric-vs-substance`](https://github.com/netch-git/ai-rhetoric-vs-substance)） | 計量書誌学・生成AI | *Generative AI Writing Style and Citation Dynamics Across Computer Science and the Social Sciences* | OpenAlex API（$N=76,949$＋1-hop引用網 $N=1,000$）・Multi-Group ITS / Event Study / PPML | [`ideas/000_ai-rhetoric-vs-substance/`](ideas/000_ai-rhetoric-vs-substance/) |
| `001` | `spun-out`（[`digital-government-citizen-trust`](https://github.com/netch-git/digital-government-citizen-trust)） | 地域DX・デジタルガバメント | デジタル行政サービスは市民の政府信頼を高めるのか？<br>*When Does Digital Government Build Citizen Trust?* | 3レベル・メタ回帰＋OECDパネル検証（UN EGDI / World Bank WGI / OECD Trust Survey） | [`ideas/001_digital-government-citizen-trust/`](ideas/001_digital-government-citizen-trust/) |
| `002` | `submitted`（[`ai-generated-image-aversion`](https://github.com/netch-git/ai-generated-image-aversion) / *Computers in Human Behavior*） | 生成AI・人間心理・実証美学 | なぜ人はAI生成画像に失望するのか？<br>*Perceptual Artifacts and Attribution Disappointment in Human Evaluations of AI-Generated Images* | MASEM（TSSEM）＋OSF公開IPD再解析＋RichHF-18K / ImageRewardDB | [`ideas/002_ai-generated-image-aversion/`](ideas/002_ai-generated-image-aversion/) |
| `003` | `spun-out`（[`algorithmic-management-wellbeing`](https://github.com/netch-git/algorithmic-management-wellbeing)） | AIと組織行動・HRM | アルゴリズム管理は従業員を疲弊させるのか、自律性を高めるのか？<br>*Empowering or Exhausting?* | 3レベル・メタ回帰＋欧州職場パネル検証（Eurofound EWCS 2024 / ILOSTAT / OECD） | [`ideas/003_algorithmic-management-wellbeing/`](ideas/003_algorithmic-management-wellbeing/) |
| `004` | `spun-out`（[`wfh-intensity-retention-meta`](https://github.com/netch-git/wfh-intensity-retention-meta)） | 組織行動・柔軟な働き方（Telework） | ハイブリッド勤務とフルリモート勤務は離職意図・職務満足・WFCに異なる効果をもたらすか<br>*Does Work-From-Home Intensity Drive Divergent Effects?* | 3レベル・メタ分析＋欧米公開パネル統合（Eurostat `lfsa_ehomp` / WFH Research SWAA） | [`ideas/004_wfh-intensity-retention-meta/`](ideas/004_wfh-intensity-retention-meta/) |
| `005` | `spun-out`（[`genai-scaffolding-vs-crutch`](https://github.com/netch-git/genai-scaffolding-vs-crutch)） | 教育工学・生成AI・認知心理 | 生成AI学習支援は「学習の足場」か「松葉杖」か<br>*Scaffolding or Crutch?* | アウトカム分離型3水準メタ分析＋国際教育統計（UNESCO UIS SDG 4 / OECD PISA 2022） | [`ideas/005_genai-scaffolding-vs-crutch/`](ideas/005_genai-scaffolding-vs-crutch/) |
| `006` | `spun-out`（[`four-day-workweek-meta`](https://github.com/netch-git/four-day-workweek-meta)） | 労働時間制度・HRM・組織行動 | 「週4日勤務（給与維持型）」は本当に生産性と健康を両立するのか？<br>*Does Pay-Preserving Work-Time Reduction Improve Well-Being?* | アウトカム分離型3水準メタ分析＋国際労働統計パネル（OECD実労働時間 / Eurostat `lfsa_ewhun2`） | [`ideas/006_four-day-workweek-meta/`](ideas/006_four-day-workweek-meta/) |
| `007` | `spun-out`（[`nudge-scale-up-attenuation`](https://github.com/netch-git/nudge-scale-up-attenuation)） | 行動公共政策・環境心理・行動経済学 | 選択アーキテクチャ（ナッジ）の実効性と「スケールアップ時の効果減衰」<br>*Choice Architecture Effectiveness and Scale-Up Attenuation* | 出版バイアス補正付き多層メタ分析（RoBMA / CR2）＋家庭エネルギー消費パネル（Eurostat `nrg_d_hhq` / World Bank WDI / OSF） | [`ideas/007_nudge-scale-up-attenuation/`](ideas/007_nudge-scale-up-attenuation/) |
| `008` | `spun-out`（[`human-ai-synergy-meta`](https://github.com/netch-git/human-ai-synergy-meta)） | 意思決定・HCI・経営情報システム | 人間とAIの協働はいつ「シナジー」から「過信・嫌悪の損失」へ転じるのか？<br>*When Does Human–AI Collaboration Yield Synergy Versus Loss?* | 二重ベースライン3水準メタ分析＋欧州企業AI導入パネル（Eurostat `isoc_eb_ain2` / OECD.AI）＋実行コード＆Colab | [`ideas/008_human-ai-synergy-meta/`](ideas/008_human-ai-synergy-meta/) |

ステータス定義：`brainstorm` → `candidate` → `selected`（個別リポジトリ移行準備） → `spun-out`（個別リポジトリへ移行完了） → `submitted`（投稿済み・ロールモデル） / `parked`（保留）

---

## ディレクトリ構成

```text
paper-idea-archive/
├── README.md                                  # 本ファイル（全体設計・テーマ一覧）
├── GEMINI.md                                  # paper-template準拠のテーマ選定・検証ルール
├── .gitignore                                 # 大容量データ・PDF・認証情報の除外規約
├── templates/
│   └── topic_proposal_template.md             # 新規テーマ提案用の標準テンプレート
├── ideas/
│   ├── 000_ai-rhetoric-vs-substance/
│   │   └── reference.md                       # テーマ000 ロールモデル参照（投稿済み）
│   ├── 001_digital-government-citizen-trust/
│   │   └── handoff.md                         # テーマ001 引継ぎ用ドキュメント
│   ├── 002_ai-generated-image-aversion/
│   │   └── proposal.md                        # テーマ002 研究設計書
│   ├── 003_algorithmic-management-wellbeing/
│   │   └── proposal.md                        # テーマ003 研究設計書
│   ├── 004_wfh-intensity-retention-meta/
│   │   └── proposal.md                        # テーマ004 研究設計書
│   ├── 005_genai-scaffolding-vs-crutch/
│   │   └── proposal.md                        # テーマ005 研究設計書
│   ├── 006_four-day-workweek-meta/
│   │   └── proposal.md                        # テーマ006 研究設計書
│   ├── 007_nudge-scale-up-attenuation/
│   │   └── proposal.md                        # テーマ007 研究設計書
│   └── 008_human-ai-synergy-meta/
│       └── proposal.md                        # テーマ008 研究設計書
├── logs/
│   ├── 2026-12-20_session-log.md              # 検討・選定セッションログ
│   ├── 2026-12-22_session-log.md              # テーマ005追加・スピンアウトログ
│   ├── 2026-12-23_session-log.md              # テーマ006スピンアウト・テーマ007追加ログ
│   └── 2026-12-25_session-log.md              # テーマ008追加・スピンアウトログ
└── outreach/
    └── note/
        ├── 2026-12-20_research-themes-note.md # note公開用記事（表なし・リンク/タグ整備済）
        └── assets/
            └── monochrome_cinema_scene.jpg    # note見出し用モノクロ映画風画像（16:9）
```

---

## 新規テーマ追加から個別リポジトリ移行までの手順

1. **テーマ起票**：`templates/topic_proposal_template.md` をコピーし、`ideas/NNN_<short-slug>/proposal.md` として作成する。
2. **実在確認（必須）**：`GEMINI.md` に従い、オープンデータURL・収録期間、投稿候補誌のAPC目安、主要先行研究のDOIを一次確認する。
3. **セッション記録**：検討経緯や却下・保留理由を `logs/YYYY-MM-DD_session-log.md` に残す。
4. **個別リポジトリへのスピンアウト**：着手決定時は [`netch-git/paper-template`](https://github.com/netch-git/paper-template) から新規リポジトリを作成し、`proposal.md` / `handoff.md` を初期設計として移行する。本リポジトリのステータスを `spun-out` に更新し、移行先URLを追記する。
