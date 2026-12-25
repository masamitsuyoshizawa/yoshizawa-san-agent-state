---
name: r529-v2-applied-fed
description: 追補 529・559 DB の本文の名伏せを V2 に載せた(12-25 05:04 JST)・今の B の写しは v2-bswap-r529-ro-b・戻しの 1 行・照らしは全部合格
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T20:10:03.963Z
---

2026-12-25 05:04 JST(台の UTC 20:04)に、529 の伏せ直しの B(B 93403d3536b05f22 = 12-25 04:24 の正本の版・dump 217fb96bf8944ac0)を V2 に載せた(追補 559・利用者の 1 行)。
- 今の V2: KG API の容器 f25589b6eca2(mount 34・一覧の API 込み)が、B の写し **v2-bswap-r529-ro-b** を読む。索引は bkb-sim-2-r529-rr-1(類似の b_graph_digest16 ff07878935efe244)。
- 戻し: `sudo python3 -B /opt/bswap-r529/ec2_bswap.py rollback /opt/bswap-r529/manifest.json`(前の容器 jrtokai-v9-kg-api-pre-bswap-r529 へ。一覧の API は前の容器にも在る)。
- 照らし: 全部の口 41 OK・本文の指紋 61 とも同じ・個人の形 8,410 が ckb の expect と同じ・24 問 合・ckb の携帯の番号の残り 0・MCP ok。
- 残した物: 前の写し v2-bswap-r502-ro-b と v2-bswap-r497-ro-b は動いたまま(メモリ 約 3,066 MiB)。止めるかは coord が諮る。
- 道具の罠: r450_uni2/smoke.py は `-I` で回すと同じ置き場の switch.py を読めない(`python3 -B smoke.py after` で回す)。24 問は台の /root/bswapchk502/facets24_check.py(目録 fa7fcb78)で take と expect after。grew は件数が増える反映だけ。

**Why:** 次の B の替え(dkb の残りの伏せ・SAT の後など)の土台。ec2_bswap の CUR_DB は今 v2-bswap-r502-ro-b のままなので、次の回は CUR_DB を r529 に直す。
**How to apply:** 次の B の入れ替えの前に、ec2_bswap.py の CUR_DB・CUR_INDEX_SRC を今の値(r529)に直す。関連: [[r552-list-api-applied-fed]]・[[v2-staging-needs-user-approval]]
