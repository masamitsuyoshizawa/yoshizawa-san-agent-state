---
name: r682-review-on-layout-rkb
description: 追補 682-A(紙面の上の名伏せの確認)の受け口の版・測り・LibreOffice と MuPDF と箱のメモリーの罠(rkb・12-29)
metadata:
  type: project
---

受け口の2 回目の点検の版は枝 rkb 54928e3f4(12-29 06:1x・1 回目は 5baefce9c)。506152803 は使わない(重い絵入りの PDF を同時に 20 件開くと受け口の箱がメモリー切れで落ちる)。点検(rev・uix)の 1 回目はこの版から。V2 は coord が打つ。

**Why:** 罠が 5 つ在った。
- V2 の印刷の像の中の台本は古い。office_engine.py と office_daemon.py を読みだけで載せないと、版の直しが効かない(fed が見つけた)。
- LibreOffice は、隠したシートでも「印刷の範囲」が在ると印刷する。
- MuPDF 1.27 の rawdict は縦書きの字の四角を 1 字ずらす(wmode 1 では起点も)。get_texttrace の四角は正しい。同じ字を書かれた順で結ぶ。
- 画像入りも紙面の形で出すと PDF が大きい(最大 90 MB)。作る数・順番待ち・控えの上限が要る。
- box_test.py は V2 の像そのものではない(同じ版の部品・印刷は手元の LibreOffice)。「V2 の像で合格」と書かない。

**How to apply:** 紙面の口を直したら、check_sheet.py の全段に加えて、同時に開く形のメモリーの山も測ってから固める。様式の決まり文句の一覧は許しが無いので空のまま。関連: [[r655-trial-registration-rkb]]・[[r681-review-on-layout-tkb]]・[[r683-vertical-black-shift-ckb]]
