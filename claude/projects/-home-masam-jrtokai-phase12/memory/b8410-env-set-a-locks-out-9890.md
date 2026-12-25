---
name: b8410-env-set-a-locks-out-9890
description: b8410.env を set -a で丸ごと読むと KG_ACCIDENT_PW(8,410 件の合言葉)も渡り、9890 を指す物が認証の誤りを続けて 700 件の正本を締め出す(12-20 に fed が起こした)
metadata:
  type: feedback
---

`~/.config/jrtokai/b8410.env` には、12-20 16:12 から KG_ACCIDENT_PW も入っている。

12-20 16:40 ごろ、fed は試しの頭で `set -a; . b8410.env` を読み、前からの 4 つの名だけを unset した。そのため、9890 を明示した試しの kg_api に、8,410 件の合言葉が渡った。そのサーバーが 9890 へ認証の誤りを続け、9890(700 件の正本)が一時、AuthenticationRateLimit で締め出された。

**Why:** Neo4j は、同じ利用者の名で認証の誤りが続くと、しばらく全部の接続を拒む。違う正本の合言葉が混ざると、ほかの担当の読みも止まる。

**How to apply:**
- 試しや台本に合言葉を渡す時は、env ファイルを丸ごと export しない。要る値だけを取り出し、その 1 つの過程にだけ渡す。
- 起こした過程の /proc/<pid>/environ の名(値は伏せる)を照らしてから、試しを回す。
- 記録に AuthenticationRateLimit が出たら、すぐ止めて、どの過程が違う合言葉を送ったかを確かめる。

関連: [[b-canonical-conn-container-env]]。
