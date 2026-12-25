---
name: r552-list-api-applied-fed
description: 追補 552・560・561 一覧の API とデモ専用の鍵を V2 に載せた(12-25 04:46 JST)・1 回目は記録の駆動 none で戻った・戻しと残した物
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T19:50:16.248Z
---

2026-12-25 04:46 JST(台の UTC 19:46)に、一覧の API(POST /v1/accident/list・/list/choices・rkb 549bcde88)とデモ専用の鍵を V2 の KG API に載せた(追補 561・利用者の 1 行)。
- 結果: run.rc 0・mount 31 → 34・新しい容器 3b736e409c88・温まり 20.7 秒・止まり 約 21〜29 秒(推定)・全部の口 41 OK(openapi 51)・悪くなった 0。
- 戻し: `sudo python3 -B /opt/r552-list-api/ec2_r552.py rollback`(前の容器 jrtokai-v9-kg-api-pre-r552)。
- 鍵: /root/r552-demo-key/demo_api_key(root 0600・指紋 9154add965f45f28 = 12-25 04:0x に作った鍵)。KG_API_KEYS の最後。デモの箱には持たせず nginx が足す予定(デモの差し替えの回・別の許し)。
- 残した物: /opt/r552-list-api・/root/r552(fp_before・run1/ = 1 回目の記録)・/home/ubuntu/r552-stage(消すかは別に諮る・追補 560 の 4)。
- 1 回目(04:24)は、照らしの「起動の記録」が読めずに自動で戻った。**V2 の KG API と B の写しは記録の駆動が none**(docker logs が読めない)、nginx とデモの箱は json-file。手元の試しの容器は V2 の容器の設定(記録の駆動など)に合わせて作る。

**Why:** 次の載せ(529・デモの差し替え)は、この後の容器(mount 34・旗と鍵つき)を土台にする。529 の ec2_bswap は mount 34 を認める形に直し済み。
**How to apply:** 529 の前の指紋は、この後の容器で取る。全部の口の照らしの前後の比べで、一覧の 2 口は今は前の記録にも在る形(--require はもう要らない)。関連: [[v2-staging-needs-user-approval]]・[[r544-demo-published-fed]]
