---
name: b-canonical-8410-dkb
description: 手元の 8,410 件の B の正本 neo4j-accident-b8410(bolt 127.0.0.1:18781)— 2026-12-20 に V2 本番の B(apply2158)を読むだけで写して立てた・digest a304aa79a9564f1a・700 件の正本 neo4j-accident-v7(9890)は b700 として残す・既定の切り替えは直す 30 本と ckb の照らしの後
metadata:
  type: project
---

- 決370 追補 417・418(利用者 2026-12-20)。計画 docs/計画_決370_B正本8410_dkb_20261220.md(改訂 3)。compose deploy/docker-compose.b8410.yml・接続の値 ~/.config/jrtokai/b8410.env(0600・NEO4J_AUTH_B8410 と KB_ACCIDENT_NEO4J_*)。
- V2 の読み: 14:04:49〜14:05:50 の 1 回の流し(r370_b8410_export.py・READ・転送 18788・見張り r370_b8410_watch.py)。止める条件に当たらず。書き出し git 外 r370/b_canonical_8410/v2_20261220/(bb816cc4f7af4a49)。
- 照らし: graph_digest a304aa79a9564f1a・schema_digest 39e41fd9c30eb355・節点 244,908・関係 467,805・ラベル 20・関係の型 21・値の型 203 行(a4e608682a9e435c)が V2 と同じ。
- 罠: 書き出しの cypher(節点を 1,000 行ずつ UNWIND)はヒープ 2 GB だと Java heap space(伏せた本文の長い節点)。流し込みの時だけ B8410_HEAP_MAX=8g で起こし、後で 2 GB に戻す。
- kb_conn の CANONICAL b に 18781 を足した(8cff2ae82)。台帳 b8410 は r370_b8410_registry.py で足す(人の確かめの後・まだ書いていない)。ingest_pipeline の reg_key は b8410 を書けない → --env b8410 を足す要る。
- **2026-12-20 18:50 に台帳を切り替えた(決370 追補 421)**: b = 8,410 件(127.0.0.1:18781)・b700 = 700 件(localhost:9890)・b8410 も在る。台帳 b8f35d256c968a55 → db7718e5dd398166。戻しは r370_b8410_registry.py --rollback(sha の照らし)。
- 罠(ckb が見つけた H1): ingest_pipeline の digests と rehearse_env の real_digests が graph_digest(u) を合言葉なしで呼び、D-KG の合言葉で B に繋いでいた(700 件は同じ合言葉なので見えなかった)。直した(cd5cdc345)。**照らしは CLI でなく G0 の関数で**(CLI は target の合言葉を入れる)。
- 罠: 演習の台(ヒープ 1G・--memory=2g)では 8,410 件の書き出しが戻らない → --b-memory 4g --b-heap 3G(a846c88b1・約 8 分)。G0 の uri_host は鍵ごとに字の形が違う(b は 127.0.0.1・dkg と b700 は localhost)。
- 12-20 19:05 に dump(20261220-1905_neo4j-accident-b8410.dump.zst・F: の N・止まる約 35 秒)・19:06 に graph_export へ 8,410 件の書き出し(演習の台が選ぶ)。
- 積荷 equip_layer は dkb が作る(coord 12-20)= 計画 docs/計画_決370_積荷equip_layer_dkb_20261220.md 改訂 0(aa404eaf0df3ddaf)・place_ledger と同じ形(G23 仮)・ckb の点検待ち・下書きの計画は 8,410 件の正本で P1〜P7 全部通る。commit は S0-c の後。
- **12-20 20:31 積荷 equip_layer の演習 合格**(実装 equip_layer_ingest.py・G23・試験 36/36・計画 012cb187cf6ff7ee = 名伏せで当たる駅 17 種を含む辺 234 本を外した版 = 決370 追補 423 の (a))= 除いた digest 不変・伏せ直し 0・LOO 646 は C の 1 行(30 秒の試し直し)をそろえると 3 回とも同じ・取引の記憶は約 8 MiB(推定)・REMOVE の戻し 56 秒。commit は S0-c の後。234 本は 17 種の人の確かめと not_names の後。
- 罠: --admin-release は札で量ごと消す([[rehearse-admin-release-deletes-labeled-containers]])・演習の G0 の X13 は dkb の作業木の .py 全部を見る(決め打ちの URI が 1 本でも在れば止まる)・X13 の口の一覧に 18781・10190・10290 を足した(12-20)。
- **12-21 14:15 積荷 equip_layer の演習 合格(駅の守り = 包み name_scrub_station 54c479dd・計画 a919ec2a・12,980 行・234 本も戻った)**。罠: HeapWatch の線を生のヒープに当てると読みの重い段で 0.91 に跳ねて止まる → G1 Old Gen の CollectionUsage に移した(fb129813c)。ヒープ 2G の容器(--volumes-from)で G23 は 82 秒・Old Gen 0.028。commit は S0-c の第 3 回の後。known_stations.json は git 外・作業の木へは本体ツリーへのリンク。
- **D-KG の原因概念 221 は 700 件の B の写しのまま**(12-21 に数えた・b_id で 221/221・頻度は 2026-08-25 の 700 件)= 全件の追加で増やしていない。B 8,410 件は 1,789(1 件だけ 1,217)。diagnose の候補の点の頻度の重みは 700 件のまま・P2 の票は D-KG を読まない。dkb の推しは一部だけ(頻度の数え直し・5 件以上の 78 を写す)= coord に答えた(rep 20261221-1132)。
- 古い残り(12-20 夜・済んだ物を含む): ckb の M2 の照らし → 書き出しを graph_export に → 演習の台で戻す照らし → equip_layer の前に dump。それまで B へ commit しない。
- 既定の切り替えの条件(dec 418): 直す 30 本(docs/一覧_B9890決め打ち_dkb_20261220.md)・起こす env の全部の照らし・ckb の照らし。関連 [[r411-equipment-layers-dkb]] [[b-canonical-conn-container-env]]

**2026-12-22 12:31 積荷 equip_layer を正本へ commit した(決370 追補 441)。**
- 計画: 673a819f62264a64(bkb rep 1152)・13,024 欄。
- digest(export_graph_apoc.graph_digest): B は a304aa79a9564f1a → 7616c6e355b309f9。13 の組を除くと a304aa79a9564f1a のまま。
- 台帳: b は 7616c6e355b309f9。b8410 の鍵は 12-20 の記録のまま(G0 は照らさない)。
- commit の前の dump: 20261222-1228_neo4j-accident-b8410(sha256 baab31266ac347d0)。
- 12-22 15:34 に commit の後の書き出し accident_b_20261222-1534(sha256 6e59259ce263634c)を取った。使い捨ての容器に戻して 7616c6e355b309f9 になった。演習の台の既定はこれ(一番新しい物を選ぶ)。前の 1906 は残す。
- **罠: 8,410 件の B の書き出しは必ず `--batch 100`**。1000 と 500 では、戻す時にヒープ 3G でも Java heap space になる(12-22 に 2 度むだにした・計画 B正本8410 の 77 行に書いてある)。
- 門: 許しの表は ckb の規則の表 d4.438.1 から読む。門 2b は Equipment の型を classify_tc(d2bc0d29301e805e)で当て直す。
- 本番(V2)への反映は別に諮る。
- **禁止(bkb 12-22 の至急の知らせ・確定)**: 8,410 件の正本へ事故を足す投入(ingest_pipeline の --payload accident・a4_prepared)をしない。
  - 訳: 番号を census(700 件)の最大 + 1 で決める(ingest_one の plan_census・register_census)ので、acc:0701 が振られ、既存の別の事故を上書きする。工程は成功で終わり、門も止めない。
  - 欄を足すだけの積荷(equip_layer・D-KG の 2 つ)は、番号を振らないので当たらない。
  - 12-20 18:50 の後の commit は 3 つだけで、事故を足す道は使っていない。
  - 門で止める形は coord と決める。
