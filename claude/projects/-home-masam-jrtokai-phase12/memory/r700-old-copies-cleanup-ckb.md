---
name: r700-old-copies-cleanup-ckb
description: 追補 700 の D1(手元の古い写しの片付け)の状態と、消してはいけない版 21 の下地・諮る紙の決まり(ckb・2026-12-31)
metadata:
  type: project
---

諮る紙 = 便 20261231-1109(ckb・約 117 GB・箱 18 個(dkb-restore572-3g は外した)。**追補 708(利用者の決め 12-31): V2 への反映(追補 705・707)を確かめた後まで消さない・dkbtest-ccopy-b-3 も止めない・消す行も作らない。その時に coord がもう一度尋ねる(今の決めは許しではない)。一覧は測り直し、705・707 で出来た物は消す側に入れない。**答えは bkb・dkb・fed・tkb とも済み。pla だけ待ち(箱 2 つは候補の外)。消しは 0。候補の一覧と照らしの道具 = 私有 r370/r700_ckb の cand.py・refs2.py(消す直前にやり直す)。

**消してはいけない物(版 21 の下地):** uix の作業の木の私有 release/layout(2,543 件・そこにだけ在る)・r370 の draft_r572q(5,835 件)・pdf_unmask_509/work_fin/inv18(一覧)・personal_mask_20261224/pdf_499c(32 件)。

**Why:** 初めの一覧で「後の版が在る」だけを見て draft_r572q と inv18 を消せる側に入れた。bkb の答えで分かった。
**How to apply:** 諮る紙に「残す物」の章を作り、上の 4 つを訳つきで載せる。組ごとに、残す側の一覧とつなぎ(symlink)が消す側を指していないかを照らす。消す行でも前後に同じ照らし。D3 は各版の index.json を残す。候補に入れない: 名の無い volume 340 個・F: の控え・私有 coord・D7 の大半・bswap_pos624・index_r624_bkb。V2 の分は 1-4 の後。docker の prune は使わない。
