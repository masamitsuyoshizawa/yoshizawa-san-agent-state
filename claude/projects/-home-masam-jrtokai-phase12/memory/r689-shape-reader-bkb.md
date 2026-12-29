---
name: r689-shape-reader-bkb
description: Excel の図形の字を読む部品 shape_text(2133f41b0)は 8,062 件で止まり 0・押しボタンと隠した図形では流れを止めない
metadata:
  type: project
---

追補 689 の Y と 692。部品 = `knowledge_kb_v8/scripts/bkb/shape_text.py` コミット 2133f41b0(枝 bkb・main に無い)。組み込みは rkb。

- 2026-12-29 に登録済みの Excel 8,062 件で 1 度だけ数えた(許し 692・使い終わり)。止まり 0・r683 と合わない 1,523 件は全部、押しボタン 1,508 と隠した図形 15。
- **Why:** 押しボタンと隠した図形で流れを止めると、次の登録の約 2 割が人の確認に回る。
- **How to apply:** 原本をもう 1 度読むには、新しい許しが要る。記録 `r370/r692/count_v1.jsonl` の数は使える。[[excel-shape-text-not-read]] [[r672-name-mask-rule-table-bkb]]
