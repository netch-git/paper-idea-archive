# ロールモデル参照：`000` ai-rhetoric-vs-substance

* **ID**: `000`
* **ステータス**: `submitted`（投稿済み・ロールモデル）
* **リポジトリ**: [`netch-git/ai-rhetoric-vs-substance`](https://github.com/netch-git/ai-rhetoric-vs-substance)
* **バージョン / リリース日**: `v1.1.0`（2026-12-17）
* **投稿先**: *Scientometrics*（Springer Nature `sn-jnl` 形式）
* **著者**: Koichi Yamane（Independent Researcher, Japan; ORCID: [0009-0007-8227-5727](https://orcid.org/0009-0007-8227-5727)）

---

## 研究概要

* **タイトル（英語）**：*Generative AI Writing Style and Citation Dynamics Across Computer Science and the Social Sciences*
* **領域**：計量書誌学・生成AI・学術コミュニケーション（Scientometrics）
* **データ・手法**：
  * **Phase 1（分野横断ベースライン）**：OpenAlex API（CC0、2021–2026年、$N = 76,949$ 論文）を対象に、`CS_Core`・`Biz_Mkt`・`Sociology` の月次比較を実施。Multi-Group ITS（Newey–West HAC）、Event Study、Haldane–Anscombe 共起オッズ比を推定。
  * **Phase 2（1-hop 引用ネットワーク）**：マッチドペア $N = 1,000$ 論文（被引用エッジ 13,314 件、2015–2026年キャリア履歴 83,860 件）を用い、クローズド・クリーク引用と外部引用を分離した PPML モデル等を検証。
* **再現性・監査構成（`paper-template` のモデル）**：
  * `config/` での設定・辞書外部化（`settings.yaml`, `lexicons.yaml`）
  * `src/` パイプライン＋`src/audit_manuscript_ai_style.py` による文体・書式セルフ監査
  * `tests/` のユニットテスト（4ファイル）
  * `audited_outputs/` の監査済み図表（Fig. 1–6 / Table 1–5）
  * 2026年12月16日取得の OpenAlex CC0 凍結スナップショット方針（Parquet）
