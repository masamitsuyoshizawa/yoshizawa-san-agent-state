---
name: acc-human-verdicts-use-latest-version
description: 人の判定は human_v2.json(決382 の後)で数える。human.json は改める前の古い版
metadata:
  type: feedback
---

第 1 版の答え(run_20261201-114416)の人の判定は、`batches/batch_20261201-115856/human_v2.json` が正(主の 24 問で 〇 20・△ 4)。隣の `human.json` は決382 の前(〇 17・△ 7)。

**Why:** 2026-12-23 に acc が human.json で数え、rep 0031・0235 に「人の 〇 17・一致 18/24」と書いた。報告書に載る寸前に、coord の問いで見つかった。
**How to apply:** 人の判定を使う前に、置き場の版の一覧と、それを改めた dec を見る。一致の数には、答えの版・判定の指示文の版・経路を添える(Bedrock の第 2 版は 〇 22、claude -p は 23)。関連: [[acc-qa-eval-audit-plan]]
