# セッションログ：2026-12-23

## 実施内容
1. **テーマ006（週4日勤務・給与維持型：総労働時間削減 vs. 圧縮勤務）をアーカイブに追加し、個別リポジトリへスピンアウト**
   * 仮タイトル：「週4日勤務（給与維持型）」は本当に生産性と健康を両立するのか？―総労働時間削減 vs. 圧縮勤務の分岐を検証する多層メタ分析と国際労働統計パネルの統合解析
   * 提案シートを `ideas/006_four-day-workweek-meta/proposal.md` に格納。
   * 作成リポジトリ：[`netch-git/four-day-workweek-meta`](https://github.com/netch-git/four-day-workweek-meta)（スモークテスト7件パス確認済み）
   * ステータス：`spun-out`
   * オープンデータ：OECD `OECD.ELS.SAE,DSD_HW@DF_AVG_ANN_HRS_WKD`、Eurostat `lfsa_ewhun2`（DOI: `10.2908/lfsa_ewhun2`）。
2. **テーマ007（選択アーキテクチャ／ナッジの実効性とスケールアップ時の効果減衰）をアーカイブに追加し、個別リポジトリへスピンアウト**
   * 仮タイトル：選択アーキテクチャ（ナッジ）の実効性と「スケールアップ時の効果減衰」：出版バイアス補正付き多層メタ分析と家庭エネルギー消費パネルの統合検証
   * 提案シートを `ideas/007_nudge-scale-up-attenuation/proposal.md` に格納。
   * 作成リポジトリ：[`netch-git/nudge-scale-up-attenuation`](https://github.com/netch-git/nudge-scale-up-attenuation)（スモークテスト7件パス確認済み）
   * ステータス：`spun-out`
   * オープンデータ：Eurostat `nrg_d_hhq`（DOI: `10.2908/nrg_d_hhq`）、World Bank WDI API v2、OSF（`osf.io/svz6e/`, `osf.io/ubt9a/`）。
   * Crossref API にて主要先行研究のDOI（`10.3982/ECTA18709`, `10.1073/pnas.2200300119`, `10.1073/pnas.2107346118`, Correction `10.1073/pnas.2204059119`）および各オープンデータURLの実在・疎通を確認済み（`data.worldbank.org` は HEAD リクエストで HTTP 403 が返ったが API ドキュメント URL は HTTP 200 確認済み）。
3. **テーマ002（AI生成画像への失望メカニズム）のステータスを `submitted` に更新**
   * 投稿先：*Computers in Human Behavior*（Elsevier）
   * 受付番号：`CHB-D-26-11258`（2026年12月23日受付確認）
   * 投稿タイトル：*Perceptual Artifacts and Attribution Disappointment in Human Evaluations of AI-Generated Images*
   * `README.md` および `ideas/002_ai-generated-image-aversion/proposal.md` を更新。

## 次回検討候補
* `netch-git/nudge-scale-up-attenuation` にて、`osf.io/svz6e/`・Eurostat `nrg_d_hhq`・World Bank API v2 の疎通確認、OpenAlex での2022–2026年環境・省エネRCT試験抽出（15–20本）、および $\log(N)$ 減衰グラフの試作を実施する。
* `netch-git/four-day-workweek-meta` にて、OECD 実労働時間パネル / Eurostat `lfsa_ewhun2` の取得スクリプト作成、および Campbell (2024) を起点とした照合シート・OpenAlex パイロット抽出（15–20本）を実施する。
* あるいは各スピンアウト済みリポジトリ（`001`, `003`–`005`）のデータ取得・パイロット解析を進める。
