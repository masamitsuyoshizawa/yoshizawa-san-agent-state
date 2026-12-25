---
name: comms-place-name-check-before-commit
description: 便をコミットする前に、実の駅・踏切・線の名が入っていないかを私有の道具で照らす(12-24 に dkb が駅の名を書いて push した)
metadata:
  type: feedback
---

便(docs/comms)を git add した後・コミットの前に `venv/bin/python -B knowledge_kb_v8/data/private/r370/place_name_check/check.py`(本体ツリー)を回し、rc 0 の時だけコミットする。名は画面に出ない。B が替わったら `--rebuild`(接続は dkg_env.sh)。

**Why:** 2026-12-24 10:17 に、coord が「便に場所の名を書かない」と言った便そのものに、問いの例として駅の名を 1 つ書いて push した。00:28 の便にも 3 つ在った。履歴は書き換えられない(force push 禁止)。

**How to apply:** 問いの例・見本の行がいちばん危ない。名は「(駅の名)」と書き、実の名は私有のファイルに置く。枝 dkb を main に合わせる(main に取り込む)前に coord に知らせる(履歴 2c1020e5b に名が残るため・coord は便だけを取り込む)。関連: [[r490-restore-copy-dkb]]
