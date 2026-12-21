# 研究テーマ提案シート：生成AI学習支援は「学習の足場」か「松葉杖」か

* **ID**: `005`
* **作成日**: 2026年12月22日
* **ステータス**: `spun-out`（個別リポジトリ移行完了）
* **スピンアウト先リポジトリ**: [`netch-git/genai-scaffolding-vs-crutch`](https://github.com/netch-git/genai-scaffolding-vs-crutch)
* **前提条件**: **追加アンケート・独自実験・有料DBは一切不要**（0円運用可能な多層メタ分析＋国際教育統計オープンデータ検証）
* **基本ルール**: [`netch-git/paper-template`](https://github.com/netch-git/paper-template) 準拠

---

## 1. 仮タイトルと投稿候補ジャーナル（個人単著・追加費用0円前提）

* **仮タイトル（日本語）**：生成AI学習支援は「学習の足場」か「松葉杖」か：ガードレール有無・テスト時点（支援あり vs. なし）を分離した多層メタ分析と国際教育統計のクロスレベル検証
* **仮タイトル（英語）**：*Scaffolding or Crutch? A Multilevel Meta-Analysis Separating Guardrails and Unassisted Assessment in Generative AI-Supported Learning, Integrated with Cross-National Education Indicators*

| ジャーナル名（出版社） | 方法論・スコープ適合性 | 出版形態・APC目安 |
| :--- | :--- | :--- |
| **Computers & Education**（Elsevier） | 教育工学分野の主要誌。生成AIの設計条件（ガードレール有無）と遅延・自力評価を峻別するメタ分析との親和性が高い。 | **ハイブリッド**（購読型は **APC 0円**） |
| **British Journal of Educational Technology**（Wiley） | 高等教育・中等教育でのAIチューター実践と学習定着（retention）のギャップを検証する定量レビューを安定して掲載。 | **ハイブリッド**（購読型は **APC 0円**） |
| **Computers in Human Behavior**（Elsevier） | 認知的オフローディング（cognitive offloading）や学習者エージェンシーなど心理メカニズムを軸に据える場合に適合。 | **ハイブリッド**（購読型は **APC 0円**） |

（※APCや最新のOA規定・AI利用開示規定は投稿前に各誌の公式Author Guidelinesで確認すること。）

---

## 2. 新規性・リサーチギャップ、RQと仮説モデル

### リサーチギャップと新規性
1. **「支援あり課題成績」と「支援なし自力試験」の混同**：従来の生成AI教育メタ分析の多くは、AI利用中の演習スコアとAIなしでの事後テスト・遅延テストを同一の「学習成績」にプールして正の効果量を報告してきた。しかし大規模RCT（Bastani et al., 2025）では、ガードレールなしのGPT-4利用が演習成績を上げた一方、支援なしの試験成績を対照群比で約17%低下させたことが示されている。
2. **先行メタ分析の撤回に伴う信頼できる再統合の需要**：2025年5月に *Humanities and Social Sciences Communications* に掲載された大規模ChatGPT教育メタ分析（Wang & Fan, 2025, `10.1057/s41599-025-04787-y`）は撤回（RETRACTED）されており、事前登録・コード公開・撤回論文除外を徹底した再検証の余地が大きい。
3. **マクロ教育環境との結合不足**：各国の学校ICTアクセス率や教育基盤（UNESCO UIS SDG 4 / OECD PISA 2022）を一次研究の国×年と結合し、「デジタル準備度の差がAI依存リスクを増幅するか緩和するか」を検証するクロスレベル分析が不足している。

### リサーチクエスチョン（RQ）
* **RQ1（支援条件の分離）**：生成AI学習支援の効果量（Hedges' $g$）は、「支援あり演習パフォーマンス」と「支援なし自力評価（即時・遅延）」で符号または大きさが有意に異なるか。
* **RQ2（設計ガードレールの調整効果）**：回答を直接出さない足場かけ設計（ソクラテス式対話・ヒント制限）の有無は、自力評価における負の効果（認知的オフローディングによる学習阻害）を統計的に相殺するか。
* **RQ3（国別教育インフラとの交互作用）**：各研究実施国の学校インターネット・ICT環境（UNESCO UIS 4.a.1）や基礎的リテラシー水準（OECD PISA 2022）は、生成AI学習支援の効果量異質性を説明するか。

### 主要仮説
* **H1**：ガードレールなしの生成AI利用は、支援あり演習では正の効果を示すが、支援なし自力評価では無効果または負の効果を示す。
* **H2**：足場かけ・振り返り課題を組み込んだガードレール付きAIチューターは、無制約チャットボットと比較して遅延定着スコアで有意に高い効果量を示す。
* **H3**：基礎学力やデジタルリテラシー水準が低い文脈ほど、無制約AI利用時の認知的オフローディング負債が大きくなる。

---

## 3. オープンデータ × メタ分析のデータ設計

### オープンデータ（無料公開・プログラム取得可）

| データセット名（提供機関） | 公式URL | 観測単位・主要変数 |
| :--- | :--- | :--- |
| **UNESCO UIS Bulk Data Download Service（SDG 4 Education Indicators）** | https://databrowser.uis.unesco.org/documentation/bulk | 国×年次のCSV一括取得（2026年11月更新）。学校における教育用インターネット接続率（4.a.1）、中等・高等教育修了率（4.1.2 等）、教育統計の背景指標。 |
| **OECD PISA 2022 Database** | https://www.oecd.org/en/data/datasets/pisa-2022-database.html | 参加国・地域の生徒・学校・教員質問紙および認知テスト結果。国別の数学・読解基礎水準とICT利用・自律学習傾向のベンチマークとして結合。 |

### メタ分析設計（PRISMA 2020準拠・0円運用）
* **検索データベース**：OpenAlex API、Semantic Scholar、PubMed/PMC、Crossref、arXiv、PsyArXiv、J-STAGE（撤回論文フィルタとして Crossref / Retraction Watch 相当の確認を徹底）。
* **英語検索クエリ例**：
  ```text
  ("generative AI" OR "ChatGPT" OR "LLM" OR "AI tutor")
  AND
  ("learning outcome*" OR "academic performance" OR "retention" OR "exam" OR "skill acquisition")
  AND
  ("cognitive offloading" OR "scaffolding" OR "guardrail*" OR "unassisted" OR "delayed")
  AND
  ("experiment" OR "RCT" OR "quasi-experimental")
  ```
* **組み入れ基準**：(1) 2022年11月〜2026年12月公表のRCTまたは準実験研究、(2) 中等教育・高等教育・社会人学習者を対象、(3) 対照群と介入群の平均・SD・標本サイズ $N$（または変換可能な $t$ / $F$ / $d$）を報告、(4) 撤回・訂正状況を一次ページで確認済み。
* **除外基準**：質的事例のみ、主観的満足度アンケートのみ（客観的学習成果の欠如）、同一コホートの重複論文、撤回済み文献。

---

## 4. 統計解析プロトコル（Python / R 再現設計・Colab CPU対応）

1. **アウトカム分離型の3水準メタ分析（R `metafor` + `clubSandwich`）**
   * 小標本補正済みの Hedges' $g$ に統一し、「支援あり演習」「支援なし即時テスト」「支援なし遅延テスト（1週間以上）」の3アウトカムを別個に推定する（混同プールを禁止）。
   * REML推定＋CR2頑健標準誤差を用い、同一研究内の複数アーム依存性を調整する。
2. **ガードレール × 評価時点のメタ回帰・出版バイアス検定**
   * モデレーターとして `guardrail_level`（無制約／ヒント制限／指導付き足場かけ）、科目（STEM／言語・記述）、介入期間、教育段階（中等／高等／成人）を投入。
   * $Q$ 検定、水準別 $I^2$、$\tau^2$、95%予測区間、Contour-enhanced Funnel Plot、多層 Egger 検定、Selection Model（Vevea-Hedges）を実施。
3. **マクロ教育データとのクロスレベル結合**
   * 各研究の ISO3 国コード × 年に UNESCO UIS 4.a.1 と OECD PISA 2022 国別平均スコアを結合し、教育基盤水準と効果量の関係（傾き・交互作用）をメタ回帰で検証。

---

## 5. 裏取り済みの主要先行研究（APA第7版準拠）

1. Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences*, *122*(26), e2422633122. https://doi.org/10.1073/pnas.2422633122（※2025年8月20日付のCorrectionあり。引用時に反映確認）
2. Khodjaev, B. K., Masalimova, A. R., Chistyakov, A. A., & Ay, Y. (2026). A meta-analysis of the effects of generative artificial intelligence on learning, cognitive, and linguistic outcomes. *Frontiers in Education*, Article 1971476. https://doi.org/10.3389/feduc.2026.1971476
3. Papasideri, V., Chatziioannou, S. S., & Palaiologos, P. (2026). Cognitive offloading in the age of generative AI: Effects on memory, learning, and executive function—A narrative literature review. *Journal of Clinical Psychology and Mental Health*, *4*(1), 1–6. https://doi.org/10.59657/2993-0227.brs.26.041

（※撤回注意文献：Wang & Fan, 2025, `https://doi.org/10.1057/s41599-025-04787-y` は RETRACTED のためデータ統合からは除外し、背景議論の参照にとどめる。）

---

## 6. 想定される査読者の指摘と事前対策

* **「既存の生成AI教育メタ分析と何が違うのか？」**
  → 「支援あり課題」と「支援なし自力試験」を分離した点、撤回論文・未検証文献の除外監査を明示した点、UNESCO UIS / PISA 2022 による国別調整効果を加えた点の3点を冒頭の対照表で示す。
* **「遅延テストを報告する一次研究が少なく、検出力が不足しないか？」**
  → 対象研究数 $k$ を各モデルごとに明記し、遅延テスト単体の検出力が低い場合は「支援あり vs. 支援なし」の2区分を主解析、遅延テストを副次解析・探索的解析として位置づける。
* **「個人単著での文献スクリーニングの客観性・再現性は？」**
  → OSFで検索式・除外基準・抽出表を事前登録し、AI補助の一次判定＋著者本人の全件目視監査＋2週間後の再コーディング一致率（Intra-rater reliability）を報告する。またAIツール利用は投稿誌の規定に沿って簡潔に開示する。

---

## 7. 最初の一歩（今週着手できる3ステップ）

- [ ] **マクロデータ結合表の作成**：UNESCO UIS（4.a.1 等）と OECD PISA 2022 の国別サマリー表をダウンロードし、ISO3国コードで結合する。
- [ ] **コーディング基準の固定**：「支援あり／なし」「遅延日数」「ガードレール区分（0=無制約, 1=指示・プロンプト制限, 2=設計内蔵型）」の3フラグを含む抽出シート（CSV）を確定する。
- [ ] **パイロット抽出（15–20本）**：OpenAlex API からクエリ抽出し、Bastani et al. (2025) のように支援あり・なし両方を報告している研究を起点に、効果量変換の欠損率と撤回フラグ確認スクリプトを回す。
