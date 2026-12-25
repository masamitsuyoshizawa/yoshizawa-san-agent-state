---
name: r432-dkg-concepts-dkb
description: 決370 追補 432・435・436 D-KG の原因概念の一部の増やし — 2026-12-21 に写し 78 概念(17:21)と頻度の数え直し G25(18:50)を D-KG の正本へ commit・今の D-KG は 92b9b068581d87cb
metadata:
  node_type: memory
  type: project
  originSessionId: f66ad1a4-1f43-45dd-a656-88be5e46f48b
  modified: 2026-12-21T08:53:25.699Z
---

2026-12-21 17:21 に、D-KG の正本(10090)へ写し(G24・決370 追補 435・利用者の決め)を commit した。

- **digest**: D-KG 27354365273cb606 → 28f78d324f854554(78 概念を足した。系統の辺は 0)。台帳の dkg も同じ値。
- **commit の前の物**: 書き出し dkg_20261221-1718 と dump 20261221-1718_neo4j-dkg-v1(sha256 55738424f8ac1f42)。
- **commit の後の物**: 書き出し dkg_20261221-1721。
- **数え直し(G25)は採っていない。** b_id で当てると、299 のうち 182 概念の頻度が替わる。測りの結果(決定論・C の状態をそろえた)は次のとおりで、差は小さい。
  - 概念@5: 36 → 38(良くなった 2・悪くなった 0)
  - 系統@5: 良くなった 6・悪くなった 4
  - 採るかは rep 20261221-1753 で coord に諮っている。
- **差し引きの直し(正本単位)は入れない。** 効きは、点が 4 問で替わるだけ。

**道具**(枝 dkb):
- dkg_concepts_r432.py
- 積荷 dkg_concept_copy(G24)と dkg_freq_recount(G25)
- rehearse_env --then-recount
- measure_r432_loo_combos.py(run / compare / hits・--c-fixed・--apply row)

**罠**:
- commit の G0 は台帳の vocab も照らす。KB_VOCAB_NEO4J_* が要る。
- 台は最新の書き出しを復元する。今は 78 概念を足した後の物が出てくる。

**How to apply:** G25 を採ると決まったら、(2) と同じ手順で回す: 書き出し → dump(kb_backup.sh neo4j・neo4j-dkg-v1 だけ)→ LOCKS → 予告 → ingest_pipeline --mode commit --payload dkg_freq_recount --r432-copy-record <commit の r432_copy.json>。equip_layer と時を分ける。[[rig-new-tool-x13-and-temp-tree]] [[ingest-pipeline-enforcement]]

**追補 436(18:50)**: G25 も D-KG の正本へ commit した。
- D-KG は 28f78d324f854554 → 92b9b068581d87cb(台帳も同じ値)。
- 182 概念の頻度が替わった。今は 299 概念とも 8,410 件の数え直しと一致する。
- commit の前の dump は 20261221-1848_neo4j-dkg-v1。
- 系統の得失(良 6・悪 4)は計画の 15 章に記録した。新しく封じる問いがそろった時に測り直す。
- V2 本番への反映は、別に諮る。
- KH-12 の守りは済み(枝 dkb e911e3dbc・ckb の点検 1856 は合格・低 3 も入れた)。
  - 部品 loo_data_guard.py を measure_r432_loo_combos と run_loo700_diagnose の始めで呼ぶ。
  - 照らす物: git 外の置き場 6 つ・eval_read_files() の必須・一覧のそろい。
  - 指紋は相対の道 + 中身で、木をまたいで同じ値になる。比べる回どうしで違えば止める。
  - 意味照合のモデル(bge-m3)の revision と、意味照合の成らなかった問いの数を記録に出す。
  - なぜ: ckb の 1 回目の再現では、リンクの無い木で 314 問が黙って替わった。
- main への取り込み(12-21 19:0x): 点検済みの 17 本(c42dba9ce)と後の低 3 つの直し(e60f3a635 の版)が main に入った。正本に書いた時の ingest_pipeline の版 652b5283c53f3c46 は main と同じ。点検していない 85 本(deploy/kg_api_v2 の r379・r404・r407、bulk_accept、r370_p2_* など)は枝 dkb にだけ在る(rep 1859 の 3 章)。
- 残り = V2 本番への反映の諮り(coord の側・equip_layer の commit と合わせて)と、新しく封じる問いがそろった時の測り直し。
