---
name: absence-claim-use-deploy-names
description: 「台に無い」と書く前に、載せの台本が持つ実の容器の名で探す(12-24 に AutoAccr を「V2 に無い」と誤って正本に書いた)
metadata:
  type: feedback
---

容器や部品が「その台に無い」と書く前に、載せの台本が使う実の名で探す。思い付いた語の正規表現で探さない。

**Why:** 2026-12-24 の追補 524 で、V2 の容器の名を accr・autoaccr・uix の語で探して当たり 0 だった。それで、登録の手順の正本の 3 章に「V2 の台には AutoAccr の容器が無かった」と書いた。実の名は aa357-api・aa365-reader・aa361-mcp で、載せの台本 deploy/autoaccr_r370/ec2_aa386.py の NAMES に書いてあった。後で気づき、3 章を直して coord に訂正を出した。

**How to apply:**
- 無い事を主張する時は、台本・設定にある名の一覧を先に読み、その名で探す。
- 名の一覧が見つからない時は、全部の名を並べて目で見てから「無い」と書く。
- 関連: [[same-pattern-agreement-is-not-verification]]・[[prod-version-check-mount-not-dec]]
