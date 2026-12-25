---
name: pdf-pages-outside-db-not-masked
description: 配る PDF の伏せる語は DB の本文からだけ作られ、DB に入れていない頁の名は調べられていなかった(2026-12-24・ckb が発見)
metadata:
  type: project
---

2026-12-24、原書式版の PDF 8,410 件のうち少なくとも 107 件(推定・下限)で、DB に入れていない頁に「姓 + 助役・区長」の名が伏せられずに残るのを見つけた。原因は `release_masks.py` が、同じ事故の DB の本文の伏せる前後の違いだけから語を作る事。DB の本文と AI の答えには入っていない。扱い(A 頁を外す・B 当て直す・C 配りを止める)は利用者の決め待ち。

**Why:** 「本文で伏せた」事は「配る物で伏せた」事を示さない。配る物には、本文に無い頁が在る。
**How to apply:** 伏せの確かめは、配る物そのものの全部の頁で行う。字を隠して型を見る時は、カタカナ・ひらがなも隠す(12-24 に漢字だけ隠して名が画面に出た)。関連 [[masking-does-not-cover-address-age]] [[verify-sent-payload-not-source]]。
