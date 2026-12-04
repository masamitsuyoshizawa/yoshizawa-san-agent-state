---
name: review-kit-time-is-per-save-segment
description: review_kit の答えの visible_ms・active_ms は保存ごとの区切り = 2 度保存した問いは区切りを足す(最後だけ数えると少なく出る)
metadata:
  type: reference
---

確認の道具(review_kit)の答えのファイル(answers.jsonl)は、1 つの問いを保存するたびに answers の行を書き、visible_ms・active_ms・gloss_ms はその保存までの**区切りの値**(前の保存からの分)を持つ。2 度保存した問いの時間は、全部の区切りを足す。最後の行だけ数えると少なく出る。

実例(2026-12-04・rkb): 推論 KB の第 2 回の rep 1749 で最後の区切りだけ数え、見えていた時間を 1,612.7 秒と書いた(正しくは 2,065.4 秒)。そこから出した第 3 回の見込み 70 秒の元の値(平均 70.0 秒)も、正しくは平均 120.3 秒・中央 85.2 秒だった(第 4 回の rep 2234 で訂正)。

関連: [[review-kit-answers-kit-commit-is-head]]・[[rkb-stage1-design-state]]
