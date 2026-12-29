---
name: r689-w-y-word-field-rkb
description: 追補 689 の W(決まり 1.4)・Y(Excel の図形の字)・Word の差し込みの欄の直しの、枝と版と罠(rkb・2026-12-29)
metadata:
  type: project
---

- W = 枝 rkb-r689w・530d2b6de(点検 1 回目の rev の要是正を直した版)。Word の欄の直しだけ = 枝 rkb-r689f(59e668682 の上に 1 つ・公開を諮る時に利用者が選べるように残す)。Y = 枝 rkb-r689y(W の上・Word の直しも入る)。
- 公開の一式 59e668682 は動かさない。

**Why:** 点検中・公開待ちの版が動くと、点検がやり直しになる。
**How to apply:** Word の紙面だけの字(作成者の欄など)は、直しの前の版では尋ねられずに PDF に残る。作り物の Word は core.xml に日付の欄が無いと LibreOffice が作成者を出さず、再現しない。組にした図形の在る XLS は、前からの守り static_xls が断る(緩めない)。押しボタンと隠した図形は知らせを出さず、数だけ記録する(bkb の頼み・18.9%)。[[r684-next-version-rkb]] [[notify-peer-directly-after-push]]
