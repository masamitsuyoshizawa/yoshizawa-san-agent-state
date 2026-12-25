---
name: mutant-baseline-must-pass-first
description: 壊した版の検査は、先に「壊していない版が同じ置き場で合格する」事を確かめないと、見逃し 0 が空振りになる
metadata:
  type: feedback
---

守りを 1 つずつ外した版を一時の置き場に写して試験する時、**外していない版が、同じ置き場で合格する事を先に確かめ、だめなら止める。**

**Why:** 2026-12-24 の追補 529 で、写し先に ingest_pipeline が無く、外していない版も落ちていた。3 度の便で「見逃し 0」と報告したが意味の無い数で、直すと本当の見逃しが 8 つ在った。
**How to apply:** 変異の並びの先頭に「元のまま」を入れて rc 0 を求める。足りない部品は PYTHONPATH で元の置き場を後ろに足す。関連 [[mutant-orig-text-drifts-silently]] [[r529-db-body-names-dkb]]
