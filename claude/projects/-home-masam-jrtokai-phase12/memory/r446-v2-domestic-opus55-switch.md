---
name: r446-v2-domestic-opus55-switch
description: 決370 追補 446・449 = 2026-12-22 20:34 に V2 の KG API の既定と横断の合成の既定を国内版の Opus 5.5(jp)へ切り替えた・前の容器 -pre-r446 は残す・台本 deploy/kg_api_v2/r446_domestic/
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-22T11:42:00.198Z
---

2026-12-22 20:34:41〜20:35:07(答えなかった約 26 秒)に、V2 の jrtokai-v9-kg-api を作り直した。KG_LLM_PROVIDER = bedrock-opus-5-5 と FED_FUSE_PROVIDER = bedrock-opus-5-5 の 2 つだけを替えた。台本は fed b30197e83 の deploy/kg_api_v2/r446_domestic/ec2_r446.py(--with-fuse)。前後の測り各 4 回・約 0.5 USD。V1 には触れていない。

- 前の容器 jrtokai-v9-kg-api-pre-r446 は、止めたまま・再起動 no で残す(coord の指示・消すのは別に諮る)。戻しは `sudo python3 /opt/r370-domestic446/ec2_r446.py rollback`(/root/r446/state.json の ID で照らす)。
- 測りの印 /root/r446/measure_before.used・measure_after.used が在るので、測りはもう起動しない(やり直しの道は無い作り)。
- まだ海外に回る道: 要求の provider 欄・MCP-UNI2 の uni2_ask の model 引数(UNI2_ALLOWED_MODELS が無い)。塞ぐかは別に諮る。MCP-UNI2 の既定を国内版の Haiku 5.5 にする件(追補 450)は coord が下調べ中。

**Why:** 仕様書 5.2 の「国内」の扱い。利用者が国内版への切り替えを承認した(dec 20261222-1613・1731)。

**How to apply:** V2 の KG API の容器をまた作り直す時は、この台本の形(inspect から同じ設定・create の ID を控えて start・ID で照らして戻す)を使う。mount の数は docker inspect の `{{len .Mounts}}` で数える(行の数を数えて 26 と誤り、実機は 25 だった)。関連 [[r368-v1-v2-parallel]]・[[r369-bedrock-aip-fed]]。
