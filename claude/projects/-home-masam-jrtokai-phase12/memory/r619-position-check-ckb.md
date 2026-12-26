---
name: r619-position-check-ckb
description: 決370 追補 603・619 の位置の結びと計画の、ckb の独立の照らしの状態(12-26・版 3 合格)
metadata:
  type: project
---

12-26 12:55 に dkb が計画の版 3 を手元の B の正本へ書いた(ea91f2db92828647 → 75c5a0dbd4c121d9)。書いた後の ckb の照らしも合格(after619.py・違い 0・位置の外は替わりなし)。V2 に載せる許しはまだ出ていない。場所の名か結びを替える時は位置の作り直しが要る。

- 独立の組み立て `r603_ckb/plan619_ckb_icase.json`(a51840e8ea7d2759 = 12-26 版 1)は dkb の門の入力。上書き・移動をしない。直す時は別の名で作り、訳と sha256 を知らせる。
- 台本は `knowledge_kb_v8/scripts/diag/position_check_20261226/`(plan619.py・cmp619.py・見張り guard_no_original.py)。
- 12-25 の台本 10 本(pos603 など)は名伏せ前の PDF を開く行が在り、先頭で止めてある。

**Why:** 別の仕事の道具の頭を exec で使い回し、許しの目的に当たらない資料を開いていた([[original-read-needs-material-and-purpose]])。
**How to apply:** 新しい調べは見張りを頭に入れて一から書く。古い道具の頭を使い回さない。
