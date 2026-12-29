---
name: stall-watch-r691
description: 作業が黙って止まるのを防ぐ見張りと決まり(追補 691・12-29)。coord は会話の始めと要約の後に見張りが回っているかを見る
metadata:
  type: feedback
---

12-29 に W の作りが 2 時間 50 分止まった(tkb が返事の便を出しただけで rkb に直に知らせず、coord も中継しないまま「進めている」と利用者に 2 度伝えた)。利用者が原因と防止策を求めた。

**Why:** 便は git に在るだけでは待つ側に届かない。coord が枝を見ずに進みを書くと、止まりが隠れる。
**How to apply:** (1) 担当は、担当どうしの req・rep・dec を push したら同じ手番で SendMessage。待って止める時は coord に 1 行。(2) coord は `python3 -B scripts/comms_stall_watch.py --watch` を裏で 1 本だけ回し、出たら対処して回し直す。頼んだ作業は `docs/comms/WORKING.tsv` に書く。(3) 利用者に進みを書く前に、担当の枝の最後のコミットと動きを見る。正本 = docs/運用_連絡の取りこぼし防止_20260918.md の追補 691。[[session-comms-worktree]]
