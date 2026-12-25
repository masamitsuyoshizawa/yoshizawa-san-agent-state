---
name: no-real-place-names-in-git
description: 実の踏切・駅・線の名を、git の文書と連絡文に書かない。施設の整理番号か「別の線」で書く
metadata:
  type: feedback
---

実の場所の名(踏切・駅・線)は、設計の文書・連絡文・台本に書かない。施設の台帳の整理番号(例の形 NN-NNNN)か「別の線」で書く。

**Why:** 12-25 に rkb が台帳の疑いの例として踏切の名 3 つと線の名を設計と便に書き、GitHub に上がった。coord の指摘で直した(歴史には残る)。
**How to apply:** 検査が全部通った時だけコミットへ進む形で打つ(12-25 に、当たりを見ずに push し「当たり 0」と知らせた)。架空の例の名も一部が実の名と重なる(「見本 + 漢字 1 字」が安全)。コミットの前に、docs の文書とコードを 1 つずつ `/home/masam/jrtokai-phase12/knowledge_kb_v8/data/private/r370/place_name_check/check.py --file <ファイル>` で照らす(そのままでは docs/comms しか見ない・coord 12-25)。語尾の「踏切」を省いた書き方も当たるように、語幹でも照らす。関連 [[report-hits-by-count-not-example]]
