---
name: drag-test-scroll-target-to-frame-center
description: 確認の画面のなぞりの試験で、狙いの字が資料の枠の端に在るとブラウザが枠を自動で送り、違う字が選ばれる
metadata:
  type: feedback
---

なぞりの試験の台本は、本文の要素でなく**狙いの字そのもの**を、資料の枠(.res-scroll)の真ん中に寄せてから引く。

**Why:** 2026-12-23 の 2 回目の束で、長い本文の 1 問だけ落ちた。道具の誤りではなく、枠の下端 15px の所をなぞってブラウザの自動の送りが働いていた。先に「画面が動く」「断りの後だけ」と 2 度見立てを外した。
**How to apply:** 落ちた時は、見立てを言う前に、枠の送りの記録を取って確かめる。また、画面の部品(static)を替えたら、選んだ試験でなく全部の試験を回す(layout_calib.json と test_rk_hub.py の指紋の替え漏れが 3 件出た)。関係 = [[real-diagram-legibility-not-caught-by-synthetic-review]]
