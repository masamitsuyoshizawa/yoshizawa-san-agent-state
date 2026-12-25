---
name: rig-new-tool-x13-and-temp-tree
description: 新しい部品を演習の台で回す前に、X13 の許容(DELETE など)と、一時ツリーに無いファイル(台帳 graph_registry.json)への依存を照らす
metadata:
  node_type: memory
  type: feedback
  originSessionId: f66ad1a4-1f43-45dd-a656-88be5e46f48b
  modified: 2026-12-21T07:36:13.215Z
---

新しい部品を rehearse_env の台で初めて回す前に、2 つを照らす。

1. 部品の中の DELETE・DETACH などが X13 に掛かるか。`python3 scripts/x13_static_check.py --paths <新しいファイル>` で 0 にする。許容は scripts/x13_allowlist.json に理由と dec 番号を書き、相手(ckb)に知らせる。
2. 段が演習の一時ツリーに無いファイルを読まないか。knowledge_kb_v8/data/eval/graph_registry.json は一時ツリーに無い。版の字は、その段で測った digest から作る。

**Why:** 2026-12-21 の決370 追補 432 の演習で、台の復元(約 10 分)を 2 回むだにした。1 回目は G0 の X13 に remove_new の DELETE が掛かった。2 回目は G24 の来歴の字が REGISTRY を読み、FileNotFoundError で止まった。どちらも書く前に止まったので、正本と台に害は無かった。使い捨ての DB の試験は REGISTRY を一時の物に差し替えていたため、どちらも試験で見えなかった。

**How to apply:** 新しい積荷・段を足したら、台へ出す前に X13 を新しいファイルに当てる。試験の偽の self では REGISTRY を「無い」の形にしておく。[[ingest-pipeline-enforcement]]
