---
name: snapshot-compare-drop-per-start-fields
description: 前後の応答の比べは、起動ごとに替わる欄(vocab_snapshot_id など)を外し、前の全文も私有に控える(12-24 追補 521 で見かけの外れ)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T08:38:07.877Z
---

切り替えの前後で応答の指紋を比べる台本は、容器を作り直すと必ず替わる欄を比べから外す。比べが外れた時に欄で見られるよう、前の応答の全文も私有の置き場(0600)に控える。

**Why:** 2026-12-24 の追補 521(V2 の KG API の作り直し)で、切り口別(/v1/accident/facets)だけが前後で違った。前の写しは指紋だけだったので、すぐには訳を確定できなかった。原因は meta.vocab_snapshot_id で、facet_backend._snapshot_id(digest, loaded_at, seq) が語彙を読み込んだ時刻から作るため、起動のたびに替わる。前の容器の読み込みの時刻の候補(nginx の記録で外から最初に来た要求の後の 75 秒)から値を作り直し、全体の指紋 16 桁の一致で確定した。手順の「外れたら戻す」は、coord の決めで当てはめなかった。

**How to apply:**
- 比べの台本を作る時は、応答の時刻・待ち・起動の印の欄を、コードで探して DROP に入れる。
- snap は全文も控える。今の形は deploy/kg_api_v2/r521_diagram_pdf_v2/post_check_r521.py(枝 fed 76ec7b211)。
- 指紋しか無い時は、時刻の候補から値を作り直して、全体の指紋と照らす方法が使える。
- 関連: [[prod-version-check-mount-not-dec]]
