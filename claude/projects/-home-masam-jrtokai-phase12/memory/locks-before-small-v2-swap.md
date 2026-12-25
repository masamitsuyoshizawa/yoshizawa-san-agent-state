---
name: locks-before-small-v2-swap
description: 小さな V2 の載せ替え(部品 1 つ)でも、置く前に LOCKS に予約する・12-24 追補 505 で書き忘れ事後に書いた
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T01:52:28.691Z
---

V2 の KG API に触れる載せ替えは、部品 1 つだけの小さな物でも、置く段(/opt に置く・check)の前に docs/comms/LOCKS.md に予約の行を書き、info で予告する。

**Why:** 2026-12-24 の追補 505(app.py だけの載せ替え)で、r497・r502 では書いていた予約を、新しい台本 ec2_r505.py を作った流れで書き忘れ、切り替えの後に事後の行を書いて申告した。重なる作業は無かったが、決まり(共有資源に触れる前に予約)に反した。

**How to apply:** 台本を V2 に送る命令の前に、LOCKS の行を書いたかを照らす。新しい台本を作った時ほど、前の回の手順の紙(実施の順)を写して、予約の段を落とさない。[[lessons-index]]
