---
name: r599-place-restore-plan-dkb
description: 1 回目(1,922 事故)は 12-26 00:56 に手元の正本へ書いた(B b39d4923046acffc)・V2 は fed の番・2 回目(12,901 所)は組み立て済みで門と点検の前
metadata:
  type: project
---

**12-26 01:00 の状態(ここが最新・下は古い経過)**
- 1 回目 = 計画 b1baa333800ae1ce(12-26 00:03 の版)を 00:56 に手元の正本へ書いた。版 b39d4923046acffc(12-26 の正本)。照らしは全部合。V2 用の一式は bswap_r599/ で fed に渡した(追補 608・610・614)。
- 錠: 追補 526 の登録を閉じる錠が graph_change を断った。利用者の承認(追補 614)で許す一覧に 1 行足した(368702b7d)。
- 2 回目(追補 613・615)= 12,798 行・当たる節の所 12,901・2,622 事故。場所・部署 = r608_origin/字あり_place_org_rows_v7.json・設備 = overmask_607/字あり_restore_equip_rows_v6.json(版 5・6 と、版 4 の after_mark は使わない)。仕様 = restore572_20261225/r613/spec_v1.md。組み立て = 一時の木 r2wt の r613_restore_dkb.py(まだコミットしていない)。12 行の語の答え待ち。
- 2 回目に要る物: 門・試し・守りを外す照らし・書く道具の形の足し・仕様 第 2 版・ckb の独立の照らし・rev と uix。

**Why:** 書く道具の門や錠は、写しへの書き込みでは通らない(写しの台本は工程の入口を通らない)。
**How to apply:** 計画の版ごとに、点検を頼む前に、工程の書かない試し(commit.sh dry)を終わりまで回す。

12-25 23:52 の時点: 計画は 3908dfdc9b44218b(12-25 23:49 の版・前 baaeeb9242d6cc0f → 後 b9140ad80a842147)。コードは枝 dkb 057c0621a。3 回目は rev 不合格・uix 条件付き合格で、PDF の見え方を「画面の字の形を 1 度確かめた記録」(look599.json・a543d74ec5df3f87)に替えた。言い切れない 19 組は戻さない。4 回目の頼みは 20261225-2349(5 回まで)。**手元の正本と V2 には書いていない**。合格の後 = canon599/values.sh の PIN と HG を埋め、copy_final.sh で写しに 1 度通す → 諮る材料を出し直す → 許しの後に DEC を埋めて dumpcheck.sh pre・snap.py save・commit.sh dry・commit・dumpcheck.sh post。写しの今の版は前の計画の 138800a0b5392b30。

**Why:** 利用者の指示(12-25)で急ぎの復元。結び 593 本を外して 592 本を足すので、加法だけの決まりの例外の許しが別に要る。

**How to apply:** 作り直しは私有 restore572_20261225/canon/mk599b.sh に新しい置き場を渡す。門は入力 11 の指紋を定数で固定しているので、一覧か答えが替わったら INPUTS も替える。門のコードを替えると合格の記録は使えない。写し dkb-restore572 は rkb・bkb も読むので、触る前に知らせる。諮る材料は 20261225-2307 consult-sheet(門の記録の値は合格の後に出し直す)。公開中の PDF は「画像 + 描かれない字の層」なので、見えているかは画素で決める。関連 [[r572-restore-and-mask-dkb]] [[r599-place-restore-bkb]]


**12-26 01:12 の状態(2 回目)**: 計画は確定(sha16 0fd8d84237178710 = 12-26 01:09・12,894 所・2,619 事故・前 b39d4923046acffc → 後 ea91f2db92828647)・コードはコミット 57981e21c・ckb の比べは合格・rev と uix の点検の便は 6bd5606a5。写しの試しと書く台本は私有 restore572_20261225/canon613/(1 回目の canon599 を写して直した物)。残り = 点検 2 人 → 控え(dumpcheck.sh pre)と LOCKS → coord の 2 通を values.sh の DEC へ → commit.sh dry → go2.sh(書く + 控え + V2 の一式 bswap_r613)。

**12-26 01:44: 2 回目も手元の正本へ書いた = 今の B は ea91f2db92828647**(12-26 の版・照らしは全部合)。V2 用の一式は r370/bswap_r613・fed613・便は 0147 ごろの r615-second-restore-written。残り = V2 の 2 回目(fed)・道具の穴の直し([[r613-gate-fix-before-reuse]]・直しの差は私有 r613/fix_same_count.patch)。
