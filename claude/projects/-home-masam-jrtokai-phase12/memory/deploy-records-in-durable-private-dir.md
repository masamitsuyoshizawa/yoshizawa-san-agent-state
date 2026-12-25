---
name: deploy-records-in-durable-private-dir
description: 載せの前後の照らしの記録はセッションの一時の置き場に置かない・12-24 に WSL の再起動で 534 の前の 37 口の記録が消え、前後の比べを回せなかった
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T13:25:47.833Z
---

V2 への載せの前後に回す照らし(probe_v2_ops.py の BEFORE/AFTER・指紋・compare の入力)の記録は、会話の一時の置き場(/tmp/claude-1000/… の scratchpad)に置かない。私有の置き場(knowledge_kb_v8/data/private/r370/<追補>/・0600)に置く。

**Why:** 2026-12-24、追補 534 の前の 37 口の記録 before_r534_v4.json を scratchpad に置いていた。22:13 に WSL が再起動して scratchpad ごと消え、22:21 の切り替えの後に `--compare BEFORE AFTER` を回せなかった。後の記録が全部 OK だったので実害は小さかったが、「悪くなった口が無い」は推定でしか言えなくなった。V2 の台の上の指紋(/root/r534-fp/)は残っていた。

**How to apply:** 載せの段の記録の置き場を、手順書の段 1 の前に決めて私有の置き場に作る。前の記録を取ったら、その場で指紋(sha16)を便か会話に書いておく。再起動や作業の中断の後は、まず台の上と手元の記録が残っているかを数えてから続ける。関連 [[deploy-before-fingerprint-after-other-steps]]
