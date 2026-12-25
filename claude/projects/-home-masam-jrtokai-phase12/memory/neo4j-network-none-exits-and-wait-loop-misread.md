---
name: neo4j-network-none-exits-and-wait-loop-misread
description: Neo4j の本体は --network none で起こすと直後に止まる(exit 3)・待ちの輪を上限まで回った時間を「起動の時間」と読み違えた(12-24)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-23T17:54:50.904Z
---

Neo4j の本体(neo4j:2026.03.1-community)を `--network none` で起こすと、起動の直後に「shutdown initiated by request」で止まる(exit 3)。neo4j-admin(load・dump)は網なしで動く。使い捨ての写しの本体は、`docker network create --internal` の網で起こす。

**Why:** 2026-12-24 に b_swap の手元の時間を測った時、網なしで起こした写しが止まっていたのに、待ちの輪(問いに答えるまで 2 秒ごと)を上限まで回った 235 秒を「起動から答えるまで 235 秒」と coord と README に書いた。記憶の数えが 0B だったのに気づかなかった。正しくは 12 秒だった。

**How to apply:** 待ちの輪は、成功で抜けたか上限で抜けたかを必ず印で出す(`ok=1` を出す)。容器が動いているかも輪の中で照らし、止まれば抜ける。0 や空の数えが出たら、まず対象が動いているかを疑う。[[lessons-index]]
