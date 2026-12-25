---
name: shared-password-hides-wrong-auth-target
description: 手元の Neo4j の合言葉が偶然同じだと、どの DB の合言葉で繋いでいるかの誤りが隠れる。合言葉の違う正本を足す前に、合言葉を変えた使い捨ての DB で否定例を回す
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9a237605-0d32-4e51-830d-0103b0cb8ee4
  modified: 2026-12-20T07:41:35.265Z
---

2026-12-20 の B の既定の切り替えの前の照らしで見つけた(rep 20261220-1630)。ingest_pipeline の digests() と rehearse_env の real_digests() は graph_digest(u) を合言葉なしで呼んでいた。そのため export_graph_apoc の既定で kb_conn.auth("dkg") の合言葉を使って B に繋いでいた。700 件の B と D-KG の合言葉は同じなので、何か月も通っていた。合言葉の違う 8,410 件の正本に替えると、G0 が AuthError で落ちる。kg_api/sources/config.py の B の合言葉(KG_NEO4J_PW だけを使う)も同じ形で、facets が AuthError になった。さらに、合言葉の誤りが続いたので、正本が数秒締め出された(AuthenticationRateLimit)。

**Why:** 合言葉が同じ環境では、誤った取り方をしても試験も本番も通る。CLI の道は対象を入れてから測るので、手順の照らしでも見つからない。

**How to apply:** 接続の先や合言葉が違う DB を足す・替える照らしでは、次の 2 つを照らす。
1. 合言葉の出どころを読む(どの env の名を引くか)。
2. 合言葉を変えた使い捨ての DB で、対象の合言葉だけを正しくし、ほかの系の合言葉を違う値にした否定例と、両方を同じ値にした対照を回す。

正本に誤った合言葉を何度も当てない(締め出しになる)。関連 [[b-canonical-8410-dkb]]・[[check-both-branches-of-a-condition]]。
