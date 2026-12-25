---
name: kill-only-own-pid-in-trials
description: 試しの画面を止める時は、口の番号でなく、自分が起こした pid で止める。口は先に空きを確かめる
metadata:
  type: feedback
---

試しの台本が、口の番号を 1 ずつ足し、終わりに「その口で待つプログラム」を止める作りだった。12-25 に 18995 に当たり、tkb のデモを止めてしまった(用は済んでいて実害は無し)。

**Why:** 自分の画面が起きなかった時、その口に在るのは、ほかの担当の物。
**How to apply:** 口は `bind(0)` で空きを取り、`serve & me=$!` の pid だけを止める。起きなければ、そこで終わる。関連: [[review-new-port-per-guide]]
