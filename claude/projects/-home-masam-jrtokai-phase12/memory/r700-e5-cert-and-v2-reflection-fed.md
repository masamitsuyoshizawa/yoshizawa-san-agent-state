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

- 2027-01-01 21:05 追補 715 の崩しの直し: ckb 2023 の A〜F と coord の決め 2024 を枝 fed 147288dda に(差の道具の版 dda98d966)。承認の値は 2 つ = want.sums の全桁(a7c27b7d… = 147288dda の版)と組んだ目録の全桁(a72c0a80… = 一式 r715 の版)。送る行・送り・台の上の段・起こす行・戻し・外の照らしの全部が 2 つで始める。外の照らしに logs(見本 58 事故・私有 bswap_r700_fed/log_samples_r700_v1.json 6d8970f741df18e2 = 2027-01-01 の版)。試しの入口は宛先 r700-testbed-… と印 r700-testbed-fake-net の偽の物だけ。試しは全部合・test_r715b 30/30(ad5eaa073 では 28 外れ)・実の大きさの台 60/60。
- **次:** ckb の当て直し(便 20270101-2105)の返しを待つ。外れ 0 なら coord へ 1 通(re: 1944 と 2024)で版を知らせ、req 1944 を閉じる。外れが在れば直して同じ順を繰り返す。

- 2027-01-01 21:54 ckb 2113 の G(外の照らしが want.sums に無い index_same・local_only を読み込む)を枝 fed d47d0d784 で直した(log_query_r700.py に分けた・put は put_bswap の元の台本を開かない・起こす行は承認の値を先に照らす(7)・送る行は __pycache__ を消し -B)。承認の値 = want.sums 6d3dbdb1…(d47d0d784 の版)・目録 a72c0a80…・stage_r700.sh 14771206…(当日の紙)。test_loaded_r700.py が入口から読み込まれる物を数える(coord の決め 2113)。試しは全部合・実の大きさの台 60/60。ckb へ便 2154。
- **次:** ckb の返しで外れ 0 なら、coord へ 1 通(re: 1944・2024・2113 の dec)で版・承認の値 2 つ・stage の全桁を知らせ、req 1944 を閉じる。

- 2027-01-01 22:14 ckb 2158 の H(送る行が手元の照らしの前に台へ置き場を作る)を枝 fed 9d00cfbcd で直した(台のメモリの門の前に put --dry)。want.sums 6d3dbdb1…・目録 a72c0a80… は替わらず、stage_r700.sh は 02597904…(9d00cfbcd の版)。台 60/60。ckb へ便 2214(差だけ)。want.sums の外で開く 2 つ(../r634/values_r634.json・../r634/parts/r634/facility_api.py)は coord に諮り中。**送る行は fed の作業ツリーから打つ・当日まで木の版と git の外の部品 7 つを動かさない(coord 2159)。**
- **次:** ckb が合なら、coord へ 1 通で版・承認の値 2 つ・stage の全桁 → 3 回目の点検。req 1944 を閉じる。
- coord の答え(22:1x): want.sums の外の 2 つはそのまま(r634 の設定は台本の固定の指紋で間接に承認の値に入る・施設の口の元は r700 で読まない)。**版の知らせの便に「want.sums の外で開く物と、その縛り方」として書く。**

- 2027-01-01 22:18 ckb の崩しは 4 回目(9d00cfbcd)で外れ 0。版の知らせ 20270101-2218_fed_to_coord_rep_r700-review-2-fix-done(枝 fed 0576cbd1a)を coord へ = 3 回目の点検に出す版。req 1944 は閉じた。ckb の 2218 は main に入ったら閉じる。**9d00cfbcd と作業ツリーの部品 7 つは、点検の指摘が在るまで動かさない。**

- 2027-01-01 22:5x 3 回目の点検(rev 2226・uix 2225)は台本の誤り 0、手順書だけ直す(coord 2227)。fed 1d54fb90d: README の stop-db の行に承認の値を足した・**打つ行の正本は当日の紙 DAY_SHEET_r700.md**(値を書き込み済み・欠けた時の戻しは 5 章・控えは送る前に P/bswap_r700_fed/approved_copy_r700 へ)・test_readme_r700.py 36/36(紙の行を偽の台でそのまま打つ・直す前の README で 2 外れ)・台の通し 60/60 は紙の行をそのまま打つ。台本と want.sums は 9d00cfbcd のまま。ckb に手順書だけで打つ頼み 2256 → 合なら coord へ rep(re: 2227)と 2227 を閉じる。rev・uix の点検は使い切り。
- 2027-01-01 23:18 ckb 2258(紙だけで 15 通り戻せた・字の直し 5)と coord 決め 2259 を受け、紙を a43b6de12 で直した: 0 章に台に書く行 8・どの行も cd で始め && でつなぎ「終わりの値 N」を出す(sh の rc は echo の 0 になるので、試しと台は end_rc で読む)・B-1 の後は外の照らし before 8 段が合 → stop-db・違う物は coord が記録してから時刻つきの名でよける(aside-*)・README は打つ行を持たず紙の名で指す。test_readme 73/73・台 83/83。ckb に替わった行の当て直しを頼んだ(便 2318)→ 合なら coord へ rep(re: 2227 と 2259)・2227 と ckb 2258 を閉じる。
- 2027-01-01 23:37 ckb 2321(14 行と 78 通りは合・run の行の 0 は起こせた事だけ)を受け、紙 a4b81735b に look-run(run.rc を読む・0 の時だけ after)と 0 章の書く物を足した。test_readme 79/79・台 85/85(run.* に鍵の値が出ない)。ckb に look-run の当て直しを頼んだ(便 2337)→ 合なら coord へ rep(re: 2227・2259)・2227 と 2321 を閉じる。
- 2027-01-01 23:54 ckb 2339(look-run は合・字の直し 3)と coord 決め 2339(待ちは台本の待ちの上限の和・過程を読む行・残れば coord)を受け、紙 8aa2dfbcf: 20 分(1,185 秒)の後に look-proc。test_readme 81/81・台 86/86。ckb に look-proc の当て直しを頼んだ(便 2354)→ 合なら 2227 への rep を 1 通・紙はそこで固める(ほかの足しは次の機会)。
- 2027-01-02 00:11 ckb 2357 の look-proc の案の行(ps が読めない時は「過程: 読めない」・2)と run.state の最後の行での分けを入れ、**紙は 2a65d9027 で固めた**(test_readme 82/82・台 86/86)。coord へ 2227 の返し 0011 を出し 2227 を閉じた。ckb 2357 は main に来たら閉じる。ほかの足しは次の機会(coord 2339 の 4)。
- **凍結(coord 2027-01-02 00:1x):** V2 への反映が済むまで、作業ツリーの deploy/kg_api_v2/b_swap と probe_all・git の外の部品 7 つ・私有の bswap_r700_fed と log_samples を動かさない。main の取り込みでこれらが替わる時は、取り込む前に coord へ知らせる(merge-tree の名の一覧で先に見る)。
- 環境の値の名 R700 で始まる物は包みの入口の門が止める(試しの偽の台は RSEVENT_ の名を使う)。

Related: [[r689-y-set-fed-20261230]] [[r686-links19-and-restore-dkb]] [[r705-v2-set-dkb]]
