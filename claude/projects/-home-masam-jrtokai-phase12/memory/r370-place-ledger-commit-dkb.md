---
name: r370-place-ledger-commit-dkb
description: 決370 追補 276 場所の台帳を B と語彙 DB へ当てる段 — dkb が commit と語彙 DB の型を担う・rev の v1 合格まで書かない
metadata:
  type: project
---

決370 追補 276(2026-12-11・利用者が甲を選んだ)。bkb が積荷の段の関数と演習の試験、dkb が正本への commit と語彙 DB の型の追加。rep 20261211-0924。

- dkb の懸念(高 2 つ)は coord が bkb に v1 で直すよう頼んだ: (1) Alias から SYNONYM_OF を新しい型へ張ると vocab_db_reader が edge_endpoint_outside で止まる(facets と D-KB の DB の経路が止まる)→ 新しい辺の型に (2) 台帳だけの節点を今のラベルで足すと federation の SourceB._place_dict が全部読み /federate・ask が変わり得る → 別のラベルか作らない。
- D-KG は場所を持たない = D-KG の digest は不変・C の接地も不変。

**How to apply:** rev の v1 合格と bkb の段の関数が来たら、使い捨ての写しで読み手・LOO 646 のバイト比べ・api_compare の前後 → LOCKS と予告 → 正本へ ingest_pipeline の commit → 台帳の改めと前後の digest を rep。それまで書かない。関連 [[ingest-pipeline-enforcement]] [[dict-expand-chain-replacement]]

**演習済み(12-11 12:14・rep 1214)**: rev G22 合格(bkb 3a6a5c4f4)。写しで合った = 計画 v3(写しから作り直し・sha256 d7f96dd4…・承認済みの v2 3ad67ca4 は by_line の欄が無い)・LOO 646 バイト同じ(426b1e57)・読み手と場所の辞書と schema 不変・api_compare の差は口の番号 2 と MATCH (n) の数(27,267 → 29,205)。後の digest の期待 = ega 415a98794dbbd1e2・bkb-gd-5 93bed96253a4c04b。語彙 DB の型 2 つと略称は入れていない(道具と計画が無い)。**commit は coord の dec の後**(① bkb の 2 ファイルを main へ ② 正本から計画を作り直し sha256 を照らす ③ dec ④ LOCKS ⑤ commit ⑥ digest を照らす)。計画の道具の出力は r370/place_ledger の下だけ(R370PL_OUT_NOT_PRIVATE)。

**正本に書いた(12-11 12:21・rep 1221)**: main 4b764f6cb(bkb の 3 ファイル)・計画 d7f96dd4…(正本から作り直して演習と同じ)・stem place_ledger__commit__20261211・**B の今の digest = ega 415a98794dbbd1e2・bkb-gd-5 93bed96253a4c04b(29,205 節点)**・D-KG 不変。罠 = ingest_pipeline の再開は --payload を渡さないと既定の積荷の G1 に進む(状態に payload が無い)・commit の包みは KB_CONN_MODE=commit と KG_READ_ONLY_SESSIONS=0 と KG_DKG_URI・KG_DKG_PW が要る。

**台帳の版上げの改め(追補 291・12-11 16:14・rep 1614・commit は諮り中)**: 計画 plan_v3_20261211.json(fd51cc14ea66e6d9)・bkb e187ab0a1 の段(941f254b3d4a42fe)。写しで合った = 替わる節点 2,344(ledger_version 51933b73 → 763a7705)・座標 59・LOO 646 同じ。**後の digest の期待 = ega 774d5e78a1f024a3・bkb-gd-5 1ad7f7eb0245f08a**。演習の作り = 12-03 の写しに計画 d7f96dd4 を当てて正本の今を作り直してから改めを当てる。

**12-11 16:19 止まった・案 A(coord)**: 同じ日の工程の名(place_ledger__commit__20261211)と重なり止まった(stem は日付だけで決まる)。**12-12 に同じ計画 fd51cc14…(r370/place_ledger/commit_dkb_amend_20261211/plan_v3_20261211_from_canonical.json)で回す**。回す前に B が ega 415a98794dbbd1e2 と計画の sha256 を照らし、LOCKS を取り直す。main には e187 の 2 ファイル(eeb30708a)が入り済み。

**12-11 夕 取り下げ(coord)**: 利用者が最終完成版の台帳を作った → 12-12 の 12-11 版(fd51cc14)の commit は回さない・B の LOCKS も予約しない。bkb が最終完成版で計画を作り直し → rev → dkb が写しの演習をもう一度(同じ手順)。
