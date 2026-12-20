# 研究テーマ提案シート：アルゴリズム管理と従業員のウェルビーイング

* **ID**: `003`
* **作成日**: 2026年12月20日
* **ステータス**: `spun-out`（個別リポジトリ移行完了）
* **スピンアウト先リポジトリ**: [`netch-git/algorithmic-management-wellbeing`](https://github.com/netch-git/algorithmic-management-wellbeing)
* **前提条件**: **追加アンケート・独自実験は一切不要**（多層メタ分析＋国際労働統計・欧州職場調査オープンデータ解析）
* **基本ルール**: [`netch-git/paper-template`](https://github.com/netch-git/paper-template) 準拠

---

## 1. 仮タイトルと投稿候補ジャーナル

* **仮タイトル（日本語）**：アルゴリズム管理は従業員を疲弊させるのか、自律性を高めるのか？――「支援型 vs. 監視型」の二重経路と労働市場制度の調整効果に関するクロスレベル・メタ回帰分析および欧州職場パネル検証
* **仮タイトル（英語）**：*Empowering or Exhausting? A Cross-Level Meta-Regression and European Workplace Analysis of Algorithmic Management, Autonomy, and Employee Well-Being*

| ジャーナル名（出版社） | 方法論・スコープ適合性 | 出版形態・APC目安（2026年時点） |
| :--- | :--- | :--- |
| **Journal of Business Research (JBR)**（Elsevier, SSCI Q1, IF 9.8） | 組織行動・HRM・テクノロジー導入の交差領域。メタ分析＋大規模二次データ検証との相性が極めて高い。 | **ハイブリッド**（購読型無料／Gold OA約 USD 4,290〜4,440） |
| **New Technology, Work and Employment (NTWE)**（Wiley, Q1, SJR 3.193） | アルゴリズム管理・デジタル労働の代表的専門誌。制度文脈を踏まえた国際比較を強く歓迎。 | **ハイブリッド**（購読型無料／OnlineOpen約 USD 3,610〜4,180） |
| **Human Relations**（SAGE, SSCI Q1, IF 4.6） | 組織行動・ワークデザインのトップ誌。JD-R × SDT の理論統合を伴うメタ回帰・マクロ制度分析に適合。 | **ハイブリッド**（購読型無料／SAGE Choice約 USD 3,900 / GBP 3,058） |

---

## 2. 新規性・リサーチギャップ、RQと仮説モデル

### リサーチギャップと新規性
1. **Algorithmic Management Paradox**（柔軟性・自律性向上 vs. 監視ストレス・バーンアウト）の併存（Wood et al., 2019; Ma et al., 2026）。
2. **「機能（監視 vs. 支援）」と「雇用形態（ギグ vs. 一般雇用）」の混同**：EPMメタ分析（Ravid et al., 2023）を超え、6機能（Parent-Rocheleau & Parker, 2022）と6 Rs（Kellogg et al., 2020）を横断比較。
3. **マクロ労働市場制度（団体交渉・雇用保護）の調整効果の欠落**を、ILOSTAT / OECD とのクロスレベル結合および EWCS 2024 個票検証で補完。

### RQと仮説
* **RQ1**：統合効果量と「統制・監視型 vs. 発達・支援型」での符号・大きさの差
* **RQ2**：雇用形態（ギグ vs. 一般雇用）および労働市場制度（ILOSTAT / OECD）による異質性説明力
* **RQ3**：Eurofound EWCS 2024 における「アルゴリズム管理 × 職務自律性 × 労使制度」の再現性
* **H1**（監視 vs. 支援の非対称性）、**H2**（職務自律性阻害・AI代替不安の媒介）、**H3**（ギグ労働で負の効果が大きい）、**H4**（労働制度による緩衝効果）

---

## 3. 実在確認済みのオープンデータ

| データセット名（提供機関） | 公式URL | 収録期間・カバレッジ | 主要変数 |
| :--- | :--- | :--- | :--- |
| **Eurofound EWCS 2024 & 1990–2024 Harmonised Data** | https://www.eurofound.europa.eu/en/surveys-and-data/surveys/european-working-conditions-survey/ewcs-2024/ / https://datacatalogue.ukdataservice.ac.uk/studies/study/9511 | 1990–2024年（欧州30か国以上） | アルゴリズム管理曝露、デジタル化、職務自律性、仕事強度、ウェルビーイング |
| **ILOSTAT（SDMX API, CC BY 4.0）** | https://ilostat.ilo.org/ / https://ilostat.ilo.org/resources/sdmx-tools/ | 1990年代〜最新年（180以上の国・地域） | 団体交渉カバー率、組合組織率、非正規/インフォーマル雇用率、労働時間、賃金 |
| **OECD Employment Database & AI Labour Market Monitor** | https://www.oecd.org/en/data/datasets/oecd-employment-database.html / https://www.oecd.org/en/topics/ai-and-work.html | 2000年代〜2025/2026年 | 雇用保護指標、職種別AI曝露度、労使協議・研修 |

---

## 4. PRISMA 2020 準拠のメタ分析検索設計

```text
("algorithmic management" OR "algorithmic control" OR "algorithmic HRM" OR "electronic performance monitoring" OR "AI-enabled management" OR "digital surveillance")
AND
("well-being" OR "wellbeing" OR "burnout" OR "exhaustion" OR "stress" OR "technostress" OR "job satisfaction" OR "turnover intention" OR "mental health" OR "work autonomy")
AND
("survey" OR "empirical" OR "structural equation" OR "regression" OR "correlation" OR "experiment" OR "diary")
```

* 対象期間：2015〜2026年公表。ダブルコーディング（Cohen's κ ≥ 0.80）、JBI評価、OSF事前登録。

---

## 5. 再現可能な統計解析プロトコル（R）
* パッケージ：`metafor`, `clubSandwich`, `metaSEM`, `fixest`
* 3レベル・ランダム効果モデル（REML）＋ CR2 RVE
* クロスレベル・メタ回帰（ISO3 × 調査年で ILOSTAT / OECD 結合）
* TSSEM（`metaSEM`）による連鎖媒介検証
* EWCS 2024 個票検証（国固定効果・国クラスタ頑健標準誤差）

---

## 6. 主要先行研究（5件・APA第7版）

1. Kellogg, K. C., Valentine, M. A., & Christin, A. (2020). Algorithms at work: The new contested terrain of control. *Academy of Management Annals*, *14*(1), 366–410. https://doi.org/10.5465/annals.2018.0174
2. Ma, Z., Chen, X., & Jing, B. (2026). The impact of perceived algorithmic management on employees' physical and mental health: A chain mediation analysis of frustrated work autonomy and workplace AI replacement anxiety. *Frontiers in Public Health*, *14*, Article 1877221. https://doi.org/10.3389/fpubh.2026.1877221
3. Parent-Rocheleau, X., & Parker, S. K. (2022). Algorithms as work designers: How algorithmic management influences the design of jobs. *Human Resource Management Review*, *32*(3), Article 100838. https://doi.org/10.1016/j.hrmr.2021.100838
4. Ravid, D. M., White, J. C., Tomczak, D. L., Miles, A. F., & Behrend, T. S. (2023). A meta-analysis of the effects of electronic performance monitoring on work outcomes. *Personnel Psychology*, *76*(1), 5–40. https://doi.org/10.1111/peps.12514
5. Wood, A. J., Graham, M., Lehdonvirta, V., & Hjorth, I. (2019). Good gig, bad gig: Autonomy and algorithmic control in the global gig economy. *Work, Employment and Society*, *33*(1), 56–75. https://doi.org/10.1177/0950017018785616
