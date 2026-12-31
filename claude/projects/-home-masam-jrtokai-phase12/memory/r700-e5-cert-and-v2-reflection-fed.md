---
name: r700-e5-cert-and-v2-reflection-fed
description: 追補 700・705〜709(fed・12-31)部品入り(B)に決まり点検中・B を載せる台本 r700 は値を位置入りで確定・似た事故の部品を足した(587a61111)・実の大きさの台で 52/52・点検は coord がまとめて頼む・証明書は 72391963d で点検なし
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-31T08:02:42.915Z
---

- 台本 r700 の今の版は枝 fed 587a61111(05358b036 から 4 つのファイルを替えた = 追補 707 の似た事故の部品の足し)。値 values_r700.json は位置入りで確定。組んだ目録 af88edcab402741d(私有 bswap_r700_fed/・部品なしの版 fa3d7b26a05b0a41 は名を替えて残した)。
- 返しの便: 20261231-1700_fed_to_coord_rep_r705-finalize(量り・前の姿の洗い・23 事故の作り直しの手順)と 20261231-1700_fed_to_coord_rep_r707-component(差の一覧)。rev と uix の点検は coord がまとめて頼む(fed は頼まない)。
- 実の大きさの台: `R700E_REAL=1 R700E_SCR=<別の置き場> python3 -B rig_e2e_r700.py all`。止まり 台 4.4 秒(V2 は約 30 秒の見込み)・送る物 約 550 MB・台の空きの減り 約 2.23 GB・門 2.5 GiB と合わせて始めに約 4.9 GB 要る(V2 の 12-28 は 7.2 GB)。
- 台の罠: 私有の dump は 0600 なので台では 644 に・C の dump の置き場は 755 に・施設の口は実の対応表(MAP_DIGEST e4338a61887b6aad)でないと 503・模型を mount で足すと台本の check が「mount の数 35」で正しく止める(像の /models に写す)。
- 見つけた誤り: 外の照らしの facility before が r534 の見込み(96 件)のままで、今の V2 は 99 件。r634 の設定の後の見込み(7e2da12861e06a2d)に替えた。probe_v2_ops の既定も r534 のまま(41 口を照らす時は環境の値で後の見込みを渡す)。
- 施設別の口は r700 の後 117 件で 1 回の上限 100 を超える。pages_r700.py で頁をつなぐ。
- 似た事故の部品: 今の版 9999b98143423b93(12-23 の V2 の記録)・新しい版は bkb 5f1c0bf00 の 1d5689901b967983。make_parts は `R700_BKB_REF=5f1c0bf00` で版を固定して打つ。台の問いでは直しの前後で並びが替わらなかった(効く問いは bkb か dkb に頼む)。
- 証明書の台本: 5 版目 72391963d(uix 1521 の直し・--list の全部の行の列の数)・点検は受けていない・返し便 20261231-1538_fed_to_coord_rep_r706-cert-last-fix。
- 12-31 17:30: dkb の測りで直した部品が線を外れ、載せるかは利用者の決め待ち。両方の形を残した(bf7c974fe): 部品入り = values_r700.json・af88edca・部品なし = forms/nopart/values_r700.json・fa3d7b26。台は R700E_FORM=nopart で部品なしを通す。両方 55/55(bkb の 3 問 rerank_probe_r707.json を含む・問いの字は出さない)。返し便 20261231-1730_fed_to_coord_rep_r707-rig-order。
- 12-31 18:00 追補 709: 部品入り(B)に決まった(利用者は線の外れを承知・「合格した」とは書かない)。rev と uix が 05358b036 → bf7c974fe を点検中・返しまで版を動かさない。部品なしの形の物は返しの後に消すか coord に尋ねる。23 事故の正本の直しの後に一式・索引・値の作り直しを頼まれる見込み。
- 12-31 18:35 追補 709 の点検の直し(rev・uix 1806 は部品合格・台本は要是正)を 034fd8a44 で返した(便 20261231-1835_fed_to_coord_rep_r709-r700-review-fix)。前の見込みは固定の指紋 BEFORE_KNOWN_SHA16・台の索引の版は b_snapshot.json の graph_digest.value・41 口は PROBE_B_VERSION16 も必須(前 905a565622befc28・後 70b3ff79ee7f22d8)。2 回目の点検は 23 事故の作り直しの版でまとめて 1 度。PROBE_LIST_TOTAL の既定は直さず諮り待ち。
- probe_v2_ops は PROBE_KNOWN_FACILITY と PROBE_KNOWN_FACILITY_SHA16 の両方が無ければ止まる(r700 の前 7e2da12861e06a2d・後 46c8992606105cf2)。
- V2 には何も置いていない。置くのは利用者の許しの後に coord が打つ。

Related: [[r689-y-set-fed-20261230]] [[r686-links19-and-restore-dkb]] [[r705-v2-set-dkb]]
