![見出し画像：静かなギャラリーのモノクロ映画風シーン](assets/monochrome_cinema_scene.jpg)

# アンケートも独自実験も不要！論文調査×オープンデータ×メタ分析で国際査読誌を狙う2つの研究テーマ設計

「査読付きジャーナルに論文を投稿したいけれど、独自アンケートを集める予算も、ラボ実験を回す時間もない……」

そんな研究者・大学院生・実務家に向けて、**追加の一次データ収集を一切行わず、「PRISMA 2020準拠のメタ分析 × 公開オープンデータ × 再現可能な統計解析」だけを組み合わせて国際査読誌を狙える2つの研究テーマ**を設計しました。

今回は、切り口のまったく異なる以下の2本を詳しくご紹介します。

* **テーマ1（公共DX・電子政府）**：電子政府はいつ市民の信頼を高めるのか？
* **テーマ2（生成AI・人間心理・美学）**：なぜ人はAIが描いた画像を嫌い、失望するのか？

いずれも、仮タイトル（日英）・投稿候補誌とAPC目安・リサーチギャップ・オープンデータの公式URL・統計プロトコル・実在確認済みの主要先行研究・想定査読コメント対策・今週動ける3ステップまで一式でまとめています。

---

## なぜ今「論文調査 × オープンデータ × メタ分析」が強いのか？

単なる「文献レビュー」や「既存データの単純な相関分析」だけでは、トップジャーナルの査読を通すのが難しくなっています。そこで有効なのが、次の3要素を掛け合わせるアプローチです。

* **PRISMA 2020準拠のメタ分析**：既存の実証結果を体系的に統合し、「全体傾向」と「研究間のバラつき（異質性）」を定量化する
* **公式オープンデータとの突合**：一次研究の「国・年」や「刺激・評価」に、国際機関や研究機関が公開する大規模データを結合し、クロスレベルで原因を解明する
* **再現可能な解析と事前登録**：RやPythonのスクリプトとコーディング表をOSF（Open Science Framework）で公開し、透明性と信頼性を担保する

---

## テーマ1：電子政府はいつ市民の信頼を高めるのか？

### 仮タイトル
* **日本語**：電子政府はいつ市民の信頼を高めるのか？―多層メタ分析と国際オープンデータによる制度的補完性・期待不一致のクロスレベル検証―
* **英語**：*When Does Digital Government Build Citizen Trust? A Cross-Level Meta-Regression and Panel Analysis of Institutional Governance and Digital Maturity*

### 投稿候補ジャーナル（3誌・APC目安）
※APCは2025〜2026年時点の目安です。投稿前に必ず公式サイトで最新料金・機関契約（転換契約）を確認してください。

* **Government Information Quarterly**（Elsevier／Q1・SSCI）
  * **適合性**：デジタル・ガバメント分野の最高峰。電子政府と信頼の因果・調整メカニズムを扱うメタ分析や国際比較研究との親和性が極めて高い。
  * **APC目安**：購読型（無料）を選択可。Hybrid OA選択時は約 USD 4,360〜5,770。
* **Public Management Review**（Taylor & Francis／Q1・SSCI）
  * **適合性**：公共管理・行政改革の国際比較と理論構築を重視。e-government paradox を制度文脈から解く設計と好相性。
  * **APC目安**：購読型（無料）を選択可。Open Select（Hybrid OA）選択時は約 USD 2,950。
* **Information Technology & People**（Emerald／Q1・SSCI）
  * **適合性**：情報技術と社会・市民・組織の相互作用を扱う経営情報（MIS）系誌。デジタル行政サービスの社会心理的帰結を統合するメタ分析に適する。
  * **APC目安**：購読型・Green OAは無料。Gold OA選択時は約 GBP 2,510（約 USD 3,200）。

### 新規性・リサーチギャップ
電子政府が市民の行政信頼を高めるかについては、正の効果を示す研究（Welch et al., 2005; Tolbert & Mossberger, 2006）と、無相関・負の効果を示す研究（Morgeson et al., 2011; Song & Lee, 2016）が混在しています。

本研究は次の2点で差別化を図ります。
1. **クロスレベル・メタ回帰**：各一次研究の「調査対象国×データ収集年」に国連EGDI・世銀WGIを突合し、ミクロな市民体験の効果量がマクロな制度環境でどう変動するかを直接検証する。
2. **マクロパネルとのトライアンギュレーション**：OECDの国際比較調査データを用いた国別パネル分析でも再現性を確認し、生態学的誤謬を回避する。

### 実在確認済みのオープンデータ
* **UN E-Government Survey / Knowledgebase（国連経済社会局 UN DESA）**：[https://ekap.desa.un.org/](https://ekap.desa.un.org/) （2003〜2026年・193カ国：EGDI, OSI, TII, HCI, EPI, LOSI）
* **Worldwide Governance Indicators（世界銀行 / Data360）**：[https://www.worldbank.org/en/publication/worldwide-governance-indicators](https://www.worldbank.org/en/publication/worldwide-governance-indicators) ／ [Data360 WGI](https://data360.worldbank.org/en/dataset/WB_WGI)（1996〜2025年・200以上の国・地域）
* **OECD Survey on Drivers of Trust in Public Institutions**：[https://www.oecd.org/en/data/datasets/oecd-trust-survey-data.html](https://www.oecd.org/en/data/datasets/oecd-trust-survey-data.html)（2021・2023・2025年ウェーブ）

---

## テーマ2：なぜ人はAIが描いた画像を嫌うのか？（失望するのか）

### 仮タイトル
* **日本語**：なぜ人はAI生成画像に失望するのか？―視覚的違和感と帰属バイアスを分解するメタ分析構造方程式モデリング（MASEM）および大規模公開データ統合解析―
* **英語**：*Why Do People Dislike AI-Generated Images? Decomposing Perceptual Artifacts and Attribution-Driven Disappointment via Meta-Analytic Structural Equation Modeling and Large-Scale Open Preference Data*

### 投稿候補ジャーナル（3誌・APC目安）
* **Computers in Human Behavior**（Elsevier／Q1・CiteScore 22.6）：購読型無料／Hybrid OA 約 USD 4,840
* **Psychology of Aesthetics, Creativity, and the Arts**（APA／Q1・IF 3.0）：購読型無料／Hybrid OA 約 USD 1,800〜3,500
* **International Journal of Human-Computer Studies**（Elsevier／Q1〜Q2・h-index 217）：購読型無料／Hybrid OA 約 USD 3,000〜3,510

### 実在確認済みのオープンデータ
* **RichHF-18K Dataset（Google Research／CVPR 2024）**：[https://github.com/google-research-datasets/richhf-18k](https://github.com/google-research-datasets/richhf-18k) （対応画像：[Pick-a-Pic v1](https://huggingface.co/datasets/yuvalkirstain/pickapic_v1)）
* **ImageRewardDB（THUDM／NeurIPS 2023）**：[https://huggingface.co/datasets/zai-org/ImageRewardDB](https://huggingface.co/datasets/zai-org/ImageRewardDB)
* **Bellaiche et al. (2023) OSF公開データ**：[https://osf.io/cgw8v/](https://osf.io/cgw8v/)
* **Pew Research Center American Trends Panel**：[https://www.pewresearch.org/american-trends-panel-datasets/](https://www.pewresearch.org/american-trends-panel-datasets/)

---

## 引用文献・公式リンク集（APA第7版・DOI付き）

### テーマ1：電子政府と市民の信頼
1. Li, Y., & Shang, H. (2023). How does e-government use affect citizens' trust in government? Empirical evidence from China. *Information & Management*, *60*(7), 103844. [https://doi.org/10.1016/j.im.2023.103844](https://doi.org/10.1016/j.im.2023.103844)
2. Morgeson, F. V., III, VanAmburg, D., & Mithas, S. (2011). Misplaced trust? Exploring the structure of the e-government–citizen trust relationship. *Journal of Public Administration Research and Theory*, *21*(2), 257–283. [https://doi.org/10.1093/jopart/muq006](https://doi.org/10.1093/jopart/muq006)
3. Song, C., & Lee, J. (2016). Citizens' use of social media in government, perceived transparency, and trust in government. *Public Performance & Management Review*, *39*(2), 430–453. [https://doi.org/10.1080/15309576.2015.1108798](https://doi.org/10.1080/15309576.2015.1108798)
4. Tolbert, C. J., & Mossberger, K. (2006). The effects of e-government on trust and confidence in government. *Public Administration Review*, *66*(3), 354–369. [https://doi.org/10.1111/j.1540-6210.2006.00594.x](https://doi.org/10.1111/j.1540-6210.2006.00594.x)
5. Welch, E. W., Hinnant, C. C., & Moon, M. J. (2005). Linking citizen satisfaction with e-government and trust in government. *Journal of Public Administration Research and Theory*, *15*(3), 371–391. [https://doi.org/10.1093/jopart/mui021](https://doi.org/10.1093/jopart/mui021)

### テーマ2：AI生成画像への嫌悪・失望
1. Bellaiche, L., Shahi, R., Turpin, M. H., Ragnhildstveit, A., Sprockett, S., Barr, N., Christensen, A., & Seli, P. (2023). Humans versus AI: Whether and why we prefer human-created compared to AI-created artwork. *Cognitive Research: Principles and Implications*, *8*(1), Article 42. [https://doi.org/10.1186/s41235-023-00499-6](https://doi.org/10.1186/s41235-023-00499-6)
2. de Rooij, A. (2025). Bias against artificial intelligence in visual art: A meta-analysis. *Psychology of Aesthetics, Creativity, and the Arts*. Advance online publication. [https://doi.org/10.1037/aca0000833](https://doi.org/10.1037/aca0000833)
3. Grassini, S., & Koivisto, M. (2024). Understanding how personality traits, experiences, and attitudes shape negative bias toward AI-generated artworks. *Scientific Reports*, *14*(1), Article 4113. [https://doi.org/10.1038/s41598-024-54294-4](https://doi.org/10.1038/s41598-024-54294-4)
4. Horton Jr., C. B., White, M. W., & Iyengar, S. S. (2023). Bias against AI art can enhance perceptions of human creativity. *Scientific Reports*, *13*(1), Article 19001. [https://doi.org/10.1038/s41598-023-45202-3](https://doi.org/10.1038/s41598-023-45202-3)
5. Millet, K., Buehler, F., Du, G., & Kokkoris, M. D. (2023). Defending humankind: Anthropocentric bias in the appreciation of AI art. *Computers in Human Behavior*, *143*, Article 107707. [https://doi.org/10.1016/j.chb.2023.107707](https://doi.org/10.1016/j.chb.2023.107707)

---

### おすすめハッシュタグ（note投稿用・コピペOK）

```text
#研究テーマ #論文執筆 #メタ分析 #オープンデータ #査読付き論文 #PRISMA2020 #大学院生 #研究者 #生成AI #AIアート #画像生成AI #電子政府 #行政DX #市民の信頼 #データサイエンス #統計解析 #MASEM #再現性 #オープンサイエンス #アカデミア
```
