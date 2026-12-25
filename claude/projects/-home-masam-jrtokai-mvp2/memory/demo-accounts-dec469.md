---
name: demo-accounts-dec469
description: 東京のデモの ID の使い分け(決469)と、東京の立て直しに使う compose の置き場
metadata:
  type: project
---

社内の確かめは stockmark で行う。jrtokai は 2026-12-24 から先方の管理者用(値と権限は前のまま・全員の評価と答えの記録を見られる)。customer01〜03 は自分の分だけ。

**Why:** 利用者の指示(決469)。先方の管理者が、社内で付けた評価のコメントも読める。
**How to apply:** 社内の試しの評価は先方が読む前提で書く。利用の記録の jrtokai は、この日より前は社内、後は先方と読む。顧客用は customer01〜09(04〜09 は決474)。東京の立て直しは /home/ubuntu/demo474/compose.sh。検索だけは 9 人同時で時間切れ(1 処理・CPU 約 1 つ分・2026-12-24)。合い言葉は data/private/aws_deploy/ の中だけ。手引きは社内用とお客様用(stockmark の行なし)の 2 種類。関連: [[cloud-demo-dec243-state]]

**2026-12-25(決476)に直した:** v4.0 の「検索だけ」は、9 人が同時でも最長 14.5 秒(東京・画面の形・各 3 回)。「2〜3 人まで」の案内は v3.9 だけに残る。「AI に聞く」の同時 2 件は変わらない。測りは data/private/aws_deploy/par475.py。
