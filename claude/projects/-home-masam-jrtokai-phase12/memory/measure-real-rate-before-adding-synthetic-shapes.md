---
name: measure-real-rate-before-adding-synthetic-shapes
description: 作り物の珍しい形を足して直し続ける前に、実の資料でその形がどれだけ在るかを先に測る(2026-12-30 の教訓)
metadata:
  type: feedback
---

作り物の形を足して点検と直しを重ねる前に、その形が実の資料にどれだけ在るかを測る。測りに許しが要る時は、先に coord へ頼む。

**Why:** W の点検は「行をまたぐ形」の直しで 6 回まで伸びたが、実の 300 件では候補 7,171 の内 1 だけだった。主だったのは「名と場所がつながる形」(204・3.36%)。coord も段取りの誤りと認め、次から先に測りの許しを伺うと決めた。

**How to apply:** 点検で新しい形の指摘が出たら、直す前に「実の資料で何件か」を問う。関連: [[r698-real-rate-result-bkb]]

ほかに: `docs/名伏せの決まり_体系_v2案_20261228.md` は `name_mask_rules/doc_template.md` と `rules_v1.json` から作る物。文書だけを直すと test_name_judge.py が落ちる。
