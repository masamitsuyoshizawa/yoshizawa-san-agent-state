---
name: r494-495-facets-field-and-personal-mask-dkb
description: 決370 追補 494・495(dkb)。切り口別検索の欄 summary_norm の足しと、59 事故の個人の情報の伏せ。順・版・道具・残り(12-24 01:17)
metadata:
  type: project
---

- **追補 494(利用者の許し 12-24 00:39)**: summary_norm・text_norm が、増えた 7,710 件に無く、facets が 700 件しか見ていなかった。足すのは 26,926 節点。B の版(export_graph_apoc)7616c6e355b309f9(12-22 の正本)→ 2b9c5d8cad430af6(演習 3 度とも同じ)。
  - 道具 = 枝 dkb ca49a18bf(必須 3 つを取引の中の照らしに)。rev の再判定待ち(便 20261224-0113)。**合格まで正本に書かない。** 合格したら LOCKS → 退避と dump → `ingest_pipeline --mode commit --payload normalize` → 24 問(deploy/kg_api_v2/r490_facets24_dkb)→ fed に dump と目録。
  - **ingest_pipeline.py は、494 を書くまで替えない**(rev が見た版とずれるため)。
- **追補 495(利用者の許し 12-24 00:56)**: 59 事故の住所・年齢・電話など。B で字が在る欄は 4 つだけ(Document.text・Accident.extraction_json・Accident.notes・LogEntry.content)。概況・D-KG・語彙 DB・原因の一覧は 0。だから 494 と欄が重ならない。
  - 決まりと一覧 = bkb(仮の fields_v1 は使わない・直した版の sha を待つ)。書く部品と戻し = personal_mask_ingest.py(36423bc6d)。工程へのつなぎは 494 の後。控えには伏せる前の字が入る(消す時は諮る)。
  - 索引と並べ直しの表は対で作り直す(行の作り直し = bkb の replace・表と前後の比べ = dkb)。V2 の索引は手元の rerank455/index_bkb-sim-2_bkb-rr-1 と 14 ファイルとも同じ。
- **順**: 494 を手元の正本へ → 495 を別の段で → V2 の差し替えは両方済みの版で 1 回(fed の b_swap・索引も入る)。495 が 12-24 夜までに点検に合格しない見込みなら、V2 は 494 だけ先(coord に知らせる)。
- 新しい原因 24 個は、12-24 01:09 に V2 へ反映済み(29 問とも見込みどおり)。

**Why:** 点検した版と書く版を同じにし、V2 の停止を 1 回で済ませるため。
**How to apply:** 続ける時は、まず rev の答えと bkb の一覧の新しい sha を連絡箱で見る。[[r472-dkg78-candidates-dkb]] [[b-canonical-8410-dkb]] [[next-phase-wording-not-january]]

**12-24 01:21 済み**: 追補 494 を手元の正本へ書いた(B 2b9c5d8cad430af6・24/24)。V2 用の dump と目録 = 私有 r370/bswap_r494(索引なし・待ち)。これで ingest_pipeline.py に 495 の段をつないでよい。bkb の直した一覧 = fields_v2.json(sha256 943bd834…・47 事故・rev と agy の合格まで演習だけ・6 事故を足すかは coord が諮り中)。

**12-24 01:43 の状態(追補 495・496)**: 書く道具 = 枝 dkb 58fefb171(段 G27・積荷 personal_mask・--mask-list と --mask-list-sha256)。点検の便 20261224-0142 を rev・agy に出した。一覧は合わせた fields_v4.json(sha16 a4406c34457514ee・61 事故・176 欄)に替わった(v2・v3 は使わない)。写しで当てた後の B の版 = f7cab2bd3be95d87。
- 残り: 道具の合格 + v4 の増えた分の合格(rev)→ 工程の通しの演習(rehearse_env --payload personal_mask --mask-list … --b-memory 4g --b-heap 3G)→ LOCKS・dump → commit(許し = 追補 495・496)→ 版と 24 問 → bkb が索引の行・dkb が並べ直しの表と前後の比べ → fed に dump・目録(索引入り・facets24 は値が同じ)→ V2 を 1 回で差し替え。
- 復元(決まり v9・追補 496 の 1)の比べは、伏せが正本に入った後の本文を元にした写しで。正本と V2 の書き替えは改めて諮る。
- 控えの JSON と書く前の dump に、伏せる前の字が残る。消す時期は V2 の後に諮る。

**12-24 02:36 の状態**: 伏せは**手元の B の正本に書いた**(02:32・一覧 v5 = dbb7a4f8abcc13a3・61 事故・178 欄・B 2b9c5d8cad430af6 → **a346154f6384a378**・演習と同じ)。追補 497 = 名の無い行の年齢 2 事故と PDF 59 件。道具は rev の 3 回目で合格(枝 dkb 4d6aca7d0)。
- V2 用の dump = 私有 r370/bswap_r497/(索引なしの目録だけ・fed には「まだ載せない」と伝えた)。便 20261224-0235。
- 残り: bkb の 61 事故の索引 → dkb が並べ直しの表(rerank_table_bkb.py build --index --out --dict 2 つ --prev)と前後の比べ → 索引入りの目録を fed に → V2 を 1 回で差し替え → 復元(v9)の比べ。
- 伏せる前の字が残る物(dump 0118・0122・書き出し・pipeline_state の控え JSON・bswap_r494)を消す時期は、V2 の後に諮る。

**12-24 02:52 の状態**: 索引(bkb)+ 並べ直しの表(替わり 0 行)+ 前後の比べ(472 問中 470 問が同じ・1 位は全問同じ)まで済み。V2 用の最後の一式 = 私有 r370/bswap_r497/manifest_r497.json(cac9e39512d3f273・索引つき)を fed に渡した(便 20261224-0250)。ckb の反対の側の数えも合格(0240)。
- 残り: fed の V2 差し替え(時機は coord)→ 24 問・印の 61 事故の照らし。frequency.json が新しい索引に無い件(読むコード無し)を fed・bkb に問い中。
- 次: 復元 v9 の比べ(写しだけ・位置の一覧を伏せ後の本文に合わせた版を bkb に頼んだ)。
