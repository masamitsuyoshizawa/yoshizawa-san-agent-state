---
name: neo4j-docker-stop-timeout-exit137
description: Neo4j の容器を docker stop の既定(10 秒)で止めると、閉じ終わらずに SIGKILL(exit 137)になる事がある。待ちを延ばす(-t 60)
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-19T03:37:07.558Z
---

2026-12-19 12:35 に、決370 追補 405 で V2 の戻し用 DB の 3 つ(v2-links1926-ro-c・v2-fac0623-ro-b・v2-r370-8410-b)を docker stop で止めた。3 つとも exit 137 になった。neo4j.log は「Stopping...」で終わっていて、「Stopped.」まで行っていなかった。dec 1950 で pla が止めた 3 つは exit 0 だった。どれも読み取り専用の DB なので、壊れていない見込み(推定)。

**Why:** 書き込みのできる DB なら、閉じ終わる前に切ると、起こし直す時に回復の手順が走る。待ちを延ばせば避けられる。

**How to apply:**
- Neo4j の容器を止める時は、`docker stop -t 60` のように待ちを延ばす。
- 止めた後は、exit の値と neo4j.log の最後の行を照らす。
- 起こし直す時は、neo4j.log が「Started.」まで行く事と、件数を照らす。

関連: [[recreate-from-config-image-loses-docker-cp-updates]]。
