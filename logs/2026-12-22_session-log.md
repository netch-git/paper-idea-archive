# セッションログ：2026-12-22

## 実施内容
1. **テーマ005（教育工学・生成AI・認知心理）をアーカイブに追加**
   * 仮タイトル：生成AI学習支援は「学習の足場」か「松葉杖」か：ガードレール有無・テスト時点（支援あり vs. なし）を分離した多層メタ分析と国際教育統計のクロスレベル検証（*Scaffolding or Crutch?*）
   * 提案シートを `ideas/005_genai-scaffolding-vs-crutch/proposal.md` に格納。
   * ステータス：`candidate`（個別リポジトリ移行前）
   * オープンデータ：UNESCO UIS Bulk Data Download（SDG 4, 4.a.1 等）、OECD PISA 2022 Database。
   * 特記事項：Wang & Fan (2025, `10.1057/s41599-025-04787-y`) は RETRACTED のため除外対象として明記。Bastani et al. (2025) は 2025年8月20日付 Correction の反映確認を注記。
2. **テーマ005を `netch-git/paper-template` から個別リポジトリへスピンアウト**
   * 作成リポジトリ：[`netch-git/genai-scaffolding-vs-crutch`](https://github.com/netch-git/genai-scaffolding-vs-crutch)（スモークテスト7件パス確認済み）
   * ステータス：`candidate` → `spun-out` に更新。

## 次回検討候補
* `netch-git/genai-scaffolding-vs-crutch` にて、UNESCO UIS / OECD PISA 2022 マクロデータ結合および OpenAlex パイロット抽出（15–20本・撤回フラグ確認）を実施する。
* あるいは各スピンアウト済みリポジトリ（`001`–`004`）のデータ取得・パイロット解析を進める。
