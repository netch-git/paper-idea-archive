# セッションログ：2026-12-25

## 実施内容
1. **テーマ008（人間とAIの協働：シナジー vs. 過信・嫌悪の損失）をアーカイブに追加し、実行コード＆Google Colab付きで個別リポジトリへスピンアウト**
   * 注記：ID `007` はリモート上で既に `007_nudge-scale-up-attenuation`（`spun-out`）に使用済みのため、重複回避として **`008`** として採番・登録した。
   * 仮タイトル：人間とAIの協働はいつ「シナジー」から「過信・嫌悪の損失」へ転じるのか？―意思決定・創作・誤り露出を分離した多層メタ分析と欧州企業AI導入パネルの統合検証
   * 提案シートを `ideas/008_human-ai-synergy-meta/proposal.md` に格納。
   * 作成リポジトリ：[`netch-git/human-ai-synergy-meta`](https://github.com/netch-git/human-ai-synergy-meta)（単体テスト18件・原稿監査パス確認済み）
   * 格納パイプライン：
     * `src/01_fetch_eurostat_oecd.py`（Eurostat `isoc_eb_ain2` JSON-stat 取得・サマリー表出力）
     * `src/02_fetch_openalex_pilot.py`（OpenAlex API `filter=` / `select=` 構造化取得）
     * `src/03_compute_effect_sizes.py`（二重ベースライン Hedges' *g*・Cohen's κ・NACE Rev. 2 結合）
     * `src/04_meta_analysis.R`（3水準 REML＋CR2 RVE・モデレーター回帰・多層 Egger 検定）
     * `src/05_plot_figures.py`（300 DPI 図1–3出力）
     * `src/06_audit_manuscript.py`（抄録語数・禁止語・プレースホルダ監査）
     * `scripts/apply_submission_metadata.py`（ダブルブラインド匿名化／著者情報適用）
     * `notebooks/00_run_full_pipeline_colab.ipynb`（Google Colab CPU エンドツーエンド実行ノートブック）
   * ステータス：`spun-out`

## 次回検討候補
* Google Colab またはローカル環境にて `01_fetch_eurostat_oecd.py --mode full` と `02_fetch_openalex_pilot.py --mode pilot` を実行し、`protocol/coding_template.csv` を埋めて本番メタ分析へ進む。
