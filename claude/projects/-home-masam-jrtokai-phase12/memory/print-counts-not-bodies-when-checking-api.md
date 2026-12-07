---
name: print-counts-not-bodies-when-checking-api
description: API の応答を確かめる時は、行の本文を端末に出さず、数・真偽・型・道の頭だけを出す(12-07 に acc:0001 の本文を出した)
metadata:
  type: feedback
---

2026-12-07、決371 の 4 DB の比べの後、どの口が答えたかを確かめる台本で、応答の辞書の値を「先頭 60 字」で出す分岐が /v1/accident/doc の行に当たり、事故の本文・場所・原本の名を端末に出した(連絡・コミットには出ていない・tool-results の写しを消して coord に申告)。

**Why:** 個人情報の規則(事故の本文・場所・人と組織の名を出さない)は、自分の端末の出力にも当たる。応答の形を知らずに「中身を少し出す」と、本文を持つ口に当たる。
**How to apply:** 応答を確かめる台本は、初めから数・真偽・型・鍵の名・状態の番号だけを出す形で書く(字の値は長さか sha だけ)。/v1/accident/doc・rawdata・検索の当たりなど本文を持つ口は、特に字を出さない。関連 [[bkb-mask-internals-read-limits]]
