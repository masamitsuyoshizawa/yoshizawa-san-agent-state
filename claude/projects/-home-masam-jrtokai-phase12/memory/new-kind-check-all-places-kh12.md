---
name: new-kind-check-all-places-kh12
description: 同じ扱いの物の種類(正本の DB・口・台帳の鍵など)を足したら、作る所だけでなく覚える・数える・照らす所の全部に足したかを照らす(KH-12・決370 追補 429・2026-12-21)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-20T16:37:45.462Z
---

2026-12-20、8,410 件の B の正本(18781)を足した時、kb_conn に足した後で、X13 の口の一覧・kb_backup の退避の既定・kg_api/sources/config.py・試験への足し忘れを、点検のたびに 1 つずつ後から見つけた。利用者が 12-21 に共通の KH-12 を取り入れた(追補 429)。止まった見張り・自動の処理も黙って置かず coord に知らせる・増える番号の桁を決め打ちしない、も同じ決まり。

**Why:** 作る所だけ足すと、守り(X13・退避・正本の拒み)が新しい物に効かないまま進む。

**How to apply:** 新しい DB・口・鍵・束の種類・積荷を足す依頼や dec には、「kb_conn の CANONICAL・TARGETS / X13 / kb_backup / 接続の台帳 / LOCKS / ARTIFACTS / OWNERS / env / 試験 のどこに足したか」の一覧を rep に書かせる。関連 [[count-binding-consumers-before-rewrite]] [[watcher-must-terminate]]
