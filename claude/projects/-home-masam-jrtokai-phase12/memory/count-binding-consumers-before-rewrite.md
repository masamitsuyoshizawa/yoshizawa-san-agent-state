---
name: count-binding-consumers-before-rewrite
description: 記録や承認のファイルを書き直す案を出す前に、そのファイルの指紋を binding に持つ段を全部数えて rep に書く(coord 決367 追補 236・2026-12-07)
metadata:
  node_type: memory
  type: feedback
  originSessionId: c42f9a59-4a26-4d96-9af0-ad3a7261eb7b
  modified: 2026-12-07T09:41:58.951Z
---

記録や承認のファイル(承認 /2・振り分けの記録・版・伏せの部品など)を書き直す案を出す前に、そのファイルの指紋を binding や記録に持つ段を全部数え、rep に書く。

**Why:** 2026-12-07、暗黙知の名の承認ファイルを書き直す案 A1 を推して利用者が決めた後で、抜き出し(TG4)の binding に names_approval_sha16 が入っていて 14 会話とも止まる事が分かった。実行前に止めたが、決め直し(A2)が要った。同じ日に §0-21 でも binding を読まずに「後の段は照らさない(確定)」と書いて誤った。

**How to apply:** 案を書く前に `grep -rn '<ファイルの名か関数>' knowledge_kb_v8/scripts/tacit/*.py` と pipeline.py の各段の binding の辞書を読み、指紋を持つ段の一覧を rep に表で書く。[[tkb-round0-design-state]]
