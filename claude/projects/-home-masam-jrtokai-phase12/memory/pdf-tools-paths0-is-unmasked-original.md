---
name: pdf-tools-paths0-is-unmasked-original
description: PDF の黒を外す道具の T.paths(a)[0] は名伏せ前の PDF。公開中だけを読む仕事では pubonly.py の口を使う
metadata:
  type: feedback
---

`20_strict.py` の `paths(a)` は (名伏せ前の PDF, 伏せた版) の組を返す。[0] を開くと、名伏せ前の PDF を読む事になる。

**Why:** 12-25 に ckb が、「公開中の PDF だけ」と指示された調べで [0] を 764 件・2 回開き、coord へ申告した。扱いは利用者の決め待ち。
**How to apply:** 前の部品の道を使う前に、返す道が公開中の置き場の下かを確かめ、違えば止める。公開中だけの口は私有 r370/pdf_unmask_509/work_fin/inv18/pubonly.py の `open_pub`。関連: [[original-read-needs-material-and-purpose]] [[r509-pdf-unmask-ckb]]
