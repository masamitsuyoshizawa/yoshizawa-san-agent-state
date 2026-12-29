---
name: r684-pdf-homework-bkb
description: 684-E・F と 686-R は 12-29 に閉じた。次に PDF を作り直す時の宿題(見える字に黒が掛かる 216 字)と、触らない 3 事故
metadata:
  type: project
---

12-29 に coord が 684-E・684-F・686-R を閉じた。

- **宿題**: 見えるはずの字に、となりの黒の四角がはみ出して掛かる 216 字・103 事故。次に PDF を作り直す時に、墨の 7 割以上が隠れる 5 字を先に直す。所は `$R/r684/all_v2.json`(字なし・sha16 49ccf2857bcaf0d0・台本 f864430a2)。
- **触らない**: 重ね刷りの 3 事故は、12-26 に許しを受けて黒を狭めた物。利用者の答え「いまのままで良い」(追補 687 の 5 章)で、作り直し(V)は取りやめ。数えの台本は、この 11 字を「知られた残り」に分ける(`--known $R/r684/known_v1.json`・必須)。
- 縦書きのずれで読める字は 0(8,027 事故)。

**Why:** 数は出たが、PDF の作り直しは別の許し。
**How to apply:** 作り直しの前に、数を見せて諮る。関連 [[check-version-source-before-new-finding]]・[[r683-vertical-black-shift-ckb]]・[[r672-name-mask-rule-table-bkb]]
