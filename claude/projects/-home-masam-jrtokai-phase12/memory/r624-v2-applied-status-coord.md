---
name: r624-v2-applied-status-coord
description: 追補 624〜628(場所・設備の名の伏せ字)は 12-26 に手元の正本と V2 の両方へ反映済み・今の B の版と、復元の時の教訓
metadata:
  type: project
---

追補 624〜628 は 2026-12-26 に終わった。手元の B の正本 = 4dd3504b6ae3789d(17:19・位置あり)、V2 の B = v2-bswap-r624-ro-b(18:14・5c755a8160c30c6e・位置なし・止まり 30.9 秒)。V2 とデモの一覧で、場所と図面の欄の印は 0(前 70)・設備 3 事故(PDF も黒)。

**Why:** 復元の一覧が本文と place_text だけを見て、一覧の画面が使う「結び先の節の名」(Station・Crossing・Section・Equipment の name)を見ていなかった。利用者がデモで見つけて指摘した。

**How to apply:** 伏せの残りを数える時は、画面が実際に読む欄(節の名)から数える。V2 の戻しは /opt/bswap-r624 の rollback(前の箱 -pre-bswap-r624 と r599b の写しは 12-30 まで残す)。次は追補 623(位置・デモの登録)の手元の準備で、V2 に載せる許しはまだ無い。書く便 3 通(適用・rev の合格・利用者の承認)のヘッダの欄は点検の頼みの時に入れる。関連: [[r624-fix-names-dkb]] [[r619-position-and-r620-trial-coord]] [[screen-names-use-original-chars]]
