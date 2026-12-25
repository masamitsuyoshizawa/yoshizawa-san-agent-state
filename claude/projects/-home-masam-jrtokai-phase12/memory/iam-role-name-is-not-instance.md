---
name: iam-role-name-is-not-instance
description: CloudTrail で役割の名で絞っても台は決まらない・会話の名(assumed-role の後ろ = 台の番号)で照らす(12-26 東京の 555 回を V2 と誤った)
metadata:
  type: feedback
---

CloudTrail の呼び手を「V2 の役割の名」で絞っただけで「V2 の台から」と書き、2 便で誤った。V2 の台とエージェントの EC2(jr-central-agent)が同じ IAM の役割を使っていて、東京の 555 回はエージェントの EC2 の物だった。

**Why:** 役割の名は台を決めない。同じ役割(instance profile)を複数の台が使える。台は userIdentity.arn の assumed-role の後ろの会話の名(EC2 なら台の番号)と、sourceIPAddress で決まる。

**How to apply:** 呼び手を台に結ぶ前に、会話の名を server.json などの台の番号と照らし、番地も内・外の番地と照らす。合わなければ「同じ役割の別の台」と書き、番号は出さずに git の文書と照らして台の名を当てる。関連: [[same-label-compare-contents]]
