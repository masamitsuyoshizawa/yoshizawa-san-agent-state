---
name: hub-coord-status
description: 作業場(8700)の「全体の様子」の箱に出る coord の文・お尋ね・段の印は、区切りごとに coord_status.py で書き直す
metadata:
  type: feedback
---

利用者にお尋ねを出した時・お答えを受けた時・仕事の段が変わった時は、`cd ~/dynfw-harness && python3 -B hub/coord_status.py --project dynfw-book --focus "…" --ask "…"`(お尋ねは渡した物で全て置き換え・無くなれば `--clear-asks`・段は `--stage "名の一部=now:替える名"`)で書き直す。数・今の動き・最後のループは自動で出る。

**Why:** 利用者の指示(2026-12-22)「作業場の全体の様子の箱の中の情報をタイムリーに更新するようにしてください」。手書きの文が古いまま残り、お尋ね中なのに「答える物はありません」と出ていた。
**How to apply:** 返事を書き終える前に、箱のお尋ねと返事のお願いが同じかを確かめる。関連: [[ai-hub-auto-notify]]
