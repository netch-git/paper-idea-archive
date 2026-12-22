# セッションログ：2026-12-23

## 実施内容
1. **テーマ006（週4日勤務・給与維持型：総労働時間削減 vs. 圧縮勤務）をアーカイブに追加し、個別リポジトリへスピンアウト**
   * 仮タイトル：「週4日勤務（給与維持型）」は本当に生産性と健康を両立するのか？―総労働時間削減 vs. 圧縮勤務の分岐を検証する多層メタ分析と国際労働統計パネルの統合解析
   * 提案シートを `ideas/006_four-day-workweek-meta/proposal.md` に格納。
   * 作成リポジトリ：[`netch-git/four-day-workweek-meta`](https://github.com/netch-git/four-day-workweek-meta)（スモークテスト7件パス確認済み）
   * ステータス：`spun-out`
   * オープンデータ：OECD `OECD.ELS.SAE,DSD_HW@DF_AVG_ANN_HRS_WKD`、Eurostat `lfsa_ewhun2`（DOI: `10.2908/lfsa_ewhun2`）。

## 次回検討候補
* `netch-git/four-day-workweek-meta` にて、OECD 実労働時間パネル / Eurostat `lfsa_ewhun2` の取得スクリプト作成、および Campbell (2024) を起点とした照合シート・OpenAlex パイロット抽出（15–20本）を実施する。
* あるいは各スピンアウト済みリポジトリ（`001`–`005`）のデータ取得・パイロット解析を進める。
