---
name: r717-long-table-review-kit-fed
description: 追補 717 review_kit の表の 200 行・first_rows・小さい直し 5 つ・備考の留まり(fed・2027-01-02)— 今の版は b12f63abb(67bfde474 は使わない)・案内の字は 1280x900 で長さに上限・変異の対照は前から 900 秒超え
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2027-01-01T21:24:16.645Z
---

2027-01-02 に rkb 20270102-0516 の頼みで、review_kit の図に添える表(crop の table)を 200 行まで広げ、初めに見せる行 `first_rows`([[始め, 終わり], …]・0 から・両端を含む)と釦 `rowsall`・「ここに N 行」を足した。枝 fed 8defa05c6(返し 20270102-0623)。

- 照らし: CROP_FIRST_ROWS・CROP_FIRST_ROWS_SEL_HIDDEN(sel は見せる行だけ)・REF_ROW_HIDDEN・EXTRACT_ROW_HIDDEN。ほかの表は 60 行のまま。
- static を替えたら、layout_calib の決め直し(RK_CALIB_WRITE=1)と、tests/test_rk_hub.py の STATIC_SHA の書き替え(前の値を注に残す)の 2 つが要る。
- mutants.py の全部は、対照の回し(timeout 900)が上限を超えて止まった(2027-01-02・訳は不明)。名で絞れば回る(例「表の長さ」)。
- 枝 fed には、main に無い review_kit の 12-31 の直し 3 つ(5d3ec8b4a・bb2c4dcc1・a3e12f8b4)も在る。
- 新しい形の画面なので、利用者に見せる前に agy の点検が要る(coord と rkb に伝えた)。

**Why:** 83 事故の目視の確認(経過の行が最長 151 行)で、長い事故を代表から外さない coord の決めのため。
**How to apply:** 次に review_kit の static を替える時は、上の 2 つの固定を先に直してから試しの全部を回す。関連 [[r700-e5-cert-and-v2-reflection-fed]]。

2027-01-02 追記: rkb 0647 の小さい直し 5 つ(echo・note_required・gone_rows・◆ 推定と別の答え・案内の字)を 67bfde474、rkb 0717 の備考の留まりと訳の字 whynot を b12f63abb に入れた。**67bfde474 は実の画面に使わない**(案内の字が長く、1280x900 で表の見出しを押し出し、図の最初の画面・白い窓・字の重なりの 3 つの試しが外れた)。
- 画面の字を長くする直しは、1280x900 で押し出しが起きる。図の最初の画面の試しと字の重なりの試し(合わせて約 110 秒)で先に確かめる。
- review.js の字を替えたら、mutants の元の字(当て方の試し test_rk_mutants_apply.py・1 秒未満)を先に回す。
- 番号の釦(nav.strip button)は色を持たない。状態の色が付くのは凡例の span。
- 変異の対照は、前の版 a3e12f8b4 でも 1,118 秒(今の版 1,124 秒・込み具合 2〜4/8 芯)。長いのは白い窓の試し約 370 秒と最初の画面の試し約 225 秒。直し方の案は coord へまだ出していない(上限を延ばす形と、長い 2 つを分けるか縮める形を並べる)。

2027-01-02 16:22 追記(追補 718・rkb 1610): 任意の欄 background(束・閉じない背景)・ask_parts(問いの段)・more_table(図の下の 2 つ目の表・60 行)を c28adced8 に入れた(main に取り込み済み)。試しの全部 1,561 合・外れ 0。升の中の文字の色(表の印の start/end)は coord の決めで見送り。画面の点検は、coord の判断で agy の代わりに uix が済ませた(便 20270102-1637)。

