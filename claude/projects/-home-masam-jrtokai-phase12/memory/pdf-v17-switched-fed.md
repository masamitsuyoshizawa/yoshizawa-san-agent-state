---
name: pdf-v17-switched-fed
description: PDF の版 17 を V2 へ切り替え済み(12-25 05:48 JST・fed が実行・全部合格・止まり約 28〜30 秒を外で実測)・戻しと残した物
metadata:
  type: project
---

2026-12-25 05:48 JST に PDF の版 17(対応表 sha16 da55dd077098bccf = 12-25 05:3x に手元で作った版・索引 d0cdf88082293663)を V2 に載せた(追補 564・567・利用者が fed の画面で許し・coord の合図)。
- 今の源 /opt/pdf-v17/raw・前の容器 jrtokai-v9-kg-api-pre-pdf17・戻しは `sudo python3 -B /opt/pdf17-switch/ec2_pdf17.py rollback`(版 16 へ)。
- 照らし: postverify 8,226 全部合う・33 事故とも版 17(verify_v17.py)・41 OK・MCP ok。止まりは外の healthz で 502 が 27.9〜29.9 秒。
- 台本 deploy/kg_api_v2/pdf_v17/(806e1944f)・一覧は build_lists_pdf17.py で組む(私有 r370/pdf17/)・止まりは watch_downtime.py を 1 行の前に背景で起こす。
- 残した物: /opt/pdf-v16/raw・v15・bswap-r497/raw・stage・-pre-*(休憩の間は消さない・消すのは諮る)。

**Why:** 次の PDF の版や KG API の作り直しの土台。台の root 0700 の置き場へは `sudo sh -c "cd … && …"` で入る(sudo の前の cd は通らない)。
**How to apply:** 次の版は pdf_v17 を写し、LIVE_DIR を /opt/pdf-v17/raw に。関連 [[pdf-v16-prep-fed]] [[r529-v2-applied-fed]]
