---
name: r584-r585-v171-hide1-applied-fed
description: 12-25 夕方の V2 = PDF 版 17.1・台の消し 4 つ・r502 の写しの止め・B hide1 を済ませた(fed)・今の写しは v2-bswap-hide1-ro-b・戻しの行・残す物
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-25T07:22:08.012Z
---

2026-12-25 15:38〜16:20 JST に、V2 で次を済ませた(追補 584・585・照らしは全部合格)。
- PDF の版 17.1: KG API は /opt/pdf-v171/raw を読む(台本 deploy/kg_api_v2/pdf_v171/ = e735e5877)。戻し `sudo python3 -B /opt/pdf171-switch/ec2_pdf171.py rollback`(版 17 では 2 事故の名が見えるので coord に諮ってから)。止まり 27.1〜29.1 秒。
- 台の消し: /home/ubuntu/r538-stage・/opt/bswap-r497・/opt/pdf-v15・ビルドの貯めを消した(空き 7.9G → 15G)。止まった容器 10 は読む置き場が無く起こし直せない。
- v2-bswap-r502-ro-b は止めた(消さない)。
- B hide1(5dc31624b795ccfd・人の名 1 所の伏せ): 今の写しは **v2-bswap-hide1-ro-b**・索引 bkb-sim-2-hide1-rr-1(digest16 7ae883b774eea1fa)。台本 deploy/kg_api_v2/b_swap/hide1/(fd0fd19c5・529 の ec2_bswap.py を import して今の値 3 つを替える包み)。戻し `sudo python3 -B /opt/bswap-hide1/ec2_bswap_hide1.py rollback /opt/bswap-hide1/manifest.json`。止まり 28.1〜30.1 秒。

**Why:** 次の B の替えや PDF の替えの土台。次に B を替える時は、包みの CUR_DB を v2-bswap-hide1-ro-b・CUR_INDEX_SRC を /opt/bswap-hide1/index・CUR_RAW_SRC を今の PDF の置き場に替える。
**How to apply:** r529 の写し・-pre-bswap-hide1・-pre-pdf171・/opt/pdf-v17 は 12-30 まで残す(coord)。r529 の写しと前の索引には伏せる前の字が残る。fed の手の「載せ」と「消し」の行は自動の判定で止められる(docker stop は通った)ので、利用者に fed の窓で `!` 付きで 1 行ずつ貼ってもらう。関連: [[r529-v2-applied-fed]]・[[pdf-v17-switched-fed]]
