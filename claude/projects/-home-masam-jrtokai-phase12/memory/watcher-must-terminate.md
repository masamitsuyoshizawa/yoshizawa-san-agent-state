---
name: watcher-must-terminate
description: 背景の見張りは必ず終わる形に(上限の時間・pgrep -f の自分への当たりを除く)
metadata:
  type: feedback
---

背景の見張り(until/while + sleep)は、終わる条件が必ず来る形にする。上限の時間(timeout か回数)を付け、pgrep -f の型は自分の bash -c の文字列にも当たるので除く(例 `pgrep -f ... | grep -v $$` や `[a]1_batch` の書き方)。

**Why:** 2026-12-11 に作った見張り 2 つが 2 日半回り続け、coord に指摘された(12-14)。1 つは pgrep -f が自分に当たり永久ループ、1 つは取り消した事象(SINGLE_RESUME)を待っていた。
**How to apply:** 見張りを仕掛ける時は timeout を付ける。前提が変わったら(回し方を替えた等)、待っている見張りをその場で止める。

- 2026-12-23 再発: ckb が `until ! pgrep -f "scripts/comms_unread.py"` で待ち、自分の bash の行に当たって 2 日 10 時間回った(利用者の「今動いている shell は」で見つけて止めた)。dkb にも同じ形の待ち(`pgrep -f "comms_unread.py"`)が 1 日 11 時間残っている。待つ時は `pgrep -f` を使わず、待つ相手の pid を `wait`/`kill -0` で見る。
