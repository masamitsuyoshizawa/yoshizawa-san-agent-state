---
name: r541-origin-word-rotation-fed
description: V2 の合言葉の取り替え(追補 541)は 12-25 13:58 に段 2 まで済んだ(fed)・止まり 0・前の値の控えは残す・途中で段 1 で止めた訳
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-25T03:52:33.334Z
---

12-25 に、利用者の決め(追補 541)と coord の合図で、V2 の合言葉の取り替えを始めた(fed)。

- 段 1(前と新の両方を受ける)で止めている。CloudFront は前の値のまま。段 1 は止まりが無く安全。
- 止めた訳: 照らしと窓の印の道 /health-uni2 は、実の V2 で location に access_log off が在り、印が記録に出なかった。偽の台にはその off が無く、試しは道を /v2/x に替えていた。
- 改訂 5(f8da1403b)で照らしの道を /v2/v1/healthz にし、外の 9 口を手元から番号で照らす outside_r541.py を足した。台には改訂 5 を置いた。13.4 節 1〜4 は実の台で合格(外から 6 回 → 前 6・新 0)。
- 改訂 6(a0726ce56)が 6 回目(最後)の点検に通り、12-25 13:45 に CloudFront を新へ・13:58 に前の値を外した(段 2・止まり 0・照らし全部合格・LOCKS 解放・rep 1359)。前の値の控えと .pre-r541 の 3 点は残す(片づけは別の許し)。
- 台から CloudFront へは WAF で届かない。外の照らしは手元で打つ。

**Why:** 偽の台が実の設定の形(location ごとの指令)を写していなかったので、試しが通っても実で外れた。
**How to apply:** 台本を実の台に当てる前に、偽の台の設定を実の nginx -T の形(道だけ)にそろえる。印や記録に頼る照らしは、実の台で 1 回、予行してから進む。[[ec2-nginx-conf-canonical]]
