---
name: vpcsourceip-needs-private-ip
description: aws:VpcSourceIp の絞りには、ssh の HostName(外向き)でなく describe-instances の PrivateIpAddress を使う(tkb の指摘・12-26)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-25T17:15:23.183Z
---

AWS の方針の条件 aws:VpcSourceIp は、VPC の専用の口の中での送り元の番地を見る。ssh の HostName は外向きの番地なので合わない。
tkb の試しの設定 place.json の ip と other_ip には、describe-instances の PrivateIpAddress を入れる。

**Why:** 2026-12-26 に、私が「V2 の番地の控えは ssh の HostName から」と答え、tkb に止められた。外向きの番地を入れると、絞りがどの呼び出しにも当たらない(弾くつもりの呼び出しも、通すつもりの呼び出しも)。
**How to apply:** 方針や網の絞りに番地を入れる時は、その条件が見るのが網の中か外かを先に確かめる。[[iam-role-name-is-not-instance]] と同じく、台を決めるのは名でなく台の番号と網の中の番地。
