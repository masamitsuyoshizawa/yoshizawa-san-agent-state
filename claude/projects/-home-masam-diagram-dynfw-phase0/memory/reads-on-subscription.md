---
name: reads-on-subscription
description: AI の読みは Bedrock を避けサブスクリプションで。決257 で 3 種 CLI(claude -p・codex exec・agy -p)を使う形に改めた(起動前に Bedrock の設定が無い事を確かめる)
metadata:
  node_type: memory
  type: feedback
  originSessionId: fdc4c948-da33-4847-b9a6-04212d37500d
  modified: 2026-12-18T01:23:46.843Z
---

AI の読み・比較・整形・説明の点検は、サブスクリプションの枠で回す。2026-12-18 の決257 で、3 種の CLI(`claude -p`・`codex exec`・`agy -p`)をモデルと effort を指定して使う形に改めた(決254 の「claude -p をやめ補助のエージェントで」を改めた)。起動の前に Bedrock と API 鍵の環境変数が無い事を機械で確かめ、在れば止める。

**Why:** 利用者が Bedrock のトークンの消費を抑えたい(2026-12-11・決254)。2026-12-18 に、姉妹の記録で 3 種 CLI がサブスクリプション(従量 0 USD)で動いていた事を踏まえ、利用者が 3 種 CLI を選んだ。

**How to apply:** 裏の仕事は読むだけの砂場で回し、使用量を記録する。agy には顧客の資料を渡さない。Codex の枠が尽きている間は [[codex-tokens-out-20261218]] に従う。
