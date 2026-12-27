---
name: r634-bswap-v2-done-fed
description: 追補 633・634・636 の B の入れ替え r634 は 12-27 15:58 に V2 へ済み(止まり 28 秒・後の照らし 13 種合)・PDF 版 20 は 12-28 の SAT の後・一式は dfa89d315 で固定
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-27T07:37:37.881Z
---

- 12-27 15:58 JST に V2 の B を r634 に替えた(B の版 5c755a8160c30c6e → 0b4222bcbeca2ba6・export_graph_apoc の実装)。今の写しは v2-bswap-r634-ro-b。止まり 28 秒(coord 実測)。後の照らし 13 種は全部合(便 20261227-1637)。
- 今の V2 = 新しい B + PDF 19(姿 B1)。戻しは B-1 の 1 行(b_swap/r634/README の 3 節)。両方替えた後は P-1 → B-1。
- 一式は dfa89d315 で固定(点検 6 回目まで・追補 644 の上限を使い切った)。docker は V2 が 29.4.1 で、「無い」の字が小文字(error: no such object)。
- メモリーの空けに、前の写し r593・hide1・r599 を止めた(追補 649・消していない・戻しは stop_old_r634.sh start)。r624 と r599b は動いたまま。
- 次: PDF 版 20(R5〜R8)は 12-28 の SAT の終わり(12 時半〜13 時半の見込み)の後、coord の合図で。原本の本体 40 件の前の照らし(verify_v20.py v19)は 12-28 11 時頃に打ってよい。R5 は preread.py afterb で PDF の設定の 5 欄を書く(その設定のファイルは箱の ID の頭が入るのでコミットしない)。
- 12-27 17 時から手元の B の正本は別の版になる。V2 の照らしの基準を手元の正本から取り直さない。
- 照らしの記録は私有の置き場 r370/r634_v2_checks/。docs 段は 8,410 件で約 30〜45 分(R634_EVERY 0.1 で約 29 分)。
- 12-27 17:2x: source_file の拡張子の戻し(追補 641・642・手元の正本 c8ae7e6993fb8362)の V2 への影響は壊れる所 0(便 20261227-1728)。対応表は .pdf のまま source_file と分ける(coord の決め)。D-KG の再発照合の捨てる語 XLS・XLSX と、docs の照らしの表の作り直しは、次に V2 の B を替える一式で(dkb の直し)。
- 12-27 17:50: 位置(追補 623)を V2 に載せる見積もりは 5 ファイル(accident_positions 新・一覧 2・施設の口・app.py)で全部 mount・mount 34→35・手間 11〜17 時間(便 20261227-1750)。**位置の見積もりや次の回の一式を作る前に、自分の deploy/kg_api_v2/b_swap/r623p(12-26 に作った・土台は r624)を先に見る**(1746 の便で見ずに 1 ファイルと誤った)。
- 関連: [[r620-r623-fed-20261226]] [[v2-staging-needs-user-approval]]
