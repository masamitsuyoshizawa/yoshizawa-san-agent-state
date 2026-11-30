---
name: aws-demo-tags-cmbillinggroup
description: mvp2 の AWS で EC2 と EBS を作る時は CmBillingGroup=sat-jrtokai のタグを付ける(利用者の指示・2026-11-30・決243 のクラウドのデモ)
metadata:
  type: feedback
---

EC2 のインスタンスと EBS の記憶域を作る時は、必ずタグ `CmBillingGroup=sat-jrtokai` を付ける(run-instances の --tag-specifications の instance と volume の両方)。あわせて `Project=jrtokai-mvp2-demo` も付ける。

**Why:** 2026-11-30、利用者の追加の指示(費用の振り分け)。最初の EC2(i-04bd250be56387769)は付けずに作ったので、後から instance と volume に足した。

**How to apply:** 作った物の記録は `~/jrtokai-mvp2/data/private/aws_deploy/resources.md`。ID と合言葉は同じ置き場の .env(600)だけ。AWS の操作は利用者のログインした手元の CLI(決243)。関連: [[spec-revision-three-week-report-dec213]]
