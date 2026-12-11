---
name: plan-describe-existing-parts-from-code
description: 計画で前の段の物(対照・並び)を書き直す時は、記憶でなくコードの作りを読んでから書く(段 1b で C2 を類似検索と誤記・rev 1634 高)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0934ae6b-71b5-4dab-9416-391e81b1b2ba
  modified: 2026-12-11T11:10:47.768Z
---

計画で、前の段で使った物(対照の並び・道具の作り)をもう一度書く時は、記憶や要約から書かず、道具のコード(例 r2_analogy.arrange)を読んでから書く。

**Why:** 決364 段 1b の計画 改訂 0(2026-12-11)で、対照 C2 を「様子だけの類似検索」と書いたが、道具は案 p2 の返事の仮説をその順に並べて C2 を作っていた(段 1a の計画 §3 の表にも「p2 は C2 を兼ねる」と在った)。rev 1634 が高で指摘し、生成の数が 2 倍(195 → 256 回)に変わった。利用者に諮る数が一度誤った。

**How to apply:** 計画の「比べる物」「数」の表を書く前に、その物を作る関数と前の計画の表を開いて照らす。数(呼び出し・費用)は、その作りから数え直す。関連 [[estimate-count-calls-and-inputs]]・[[assumed-current-state-without-checking]]。
