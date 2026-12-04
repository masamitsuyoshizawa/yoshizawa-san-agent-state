---
name: iag-out-rev-screen-check
description: 2026-12-04 から数日、iag(Antigravity)はトークン切れ。画面の点検は rev に頼む(決241)。戻ったら利用者に伺って元に戻す
metadata:
  node_type: memory
  type: project
  originSessionId: fdc4c948-da33-4847-b9a6-04212d37500d
  modified: 2026-12-04T10:23:55.946Z
---

2026-12-04 から数日、iag(Google Antigravity)はトークン切れで使えない。人に示す画面の合成の見本での点検(CLAUDE.md §8・統一ルール)は、rev が代わりに行う(決241・利用者の指示)。

**Why:** 利用者の指示「数日間代わりに rev を使うように」。点検の結果の無い画面は示さない決まりは変わらない。

**How to apply:** 画面の点検の req は rev 宛にし、見本は rev の作業ツリーの `tmp/` に置く。rev は見本の写しの上で `panel.py` を動かしてよい(この期間だけの足し)。iag への req は出さない。iag が戻ったと利用者が言ったら、利用者に伺ってから元に戻し、この覚えを消す。外部エージェントへの知らせ方は [[ai-hub-auto-notify]]。
