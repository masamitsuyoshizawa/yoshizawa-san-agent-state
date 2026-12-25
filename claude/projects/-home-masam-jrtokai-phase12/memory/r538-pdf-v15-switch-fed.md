---
name: r538-pdf-v15-switch-fed
description: 追補 538 で V2 の事故の PDF を pdf_v15 に切り替えた(2026-12-25 00:28・fed)・残した物・次の順
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T15:35:26.112Z
---

2026-12-25 00:25 に利用者が fed の画面で 1 行を打ち、V2 の KG API の事故の PDF の置き場を /opt/pdf-v15/raw(対応表 sha16 acc2ad3f274599d5 = 12-24 22:32 の版)へ切り替えた。run.rc は 0、止まりは約 21 秒、postverify は 8,226 が全部合い、37 口の前後で悪くなった口は 0。控えた 17 件(532 の 9・537 の 8)は開く。

- 台本は /opt/r538-pdf-v15(run_r538.sh = check → 指紋 → switch → compare → postverify)。記録は /root/r538。
- 残した物: 前の置き場 /opt/bswap-r497/raw・容器 jrtokai-v9-kg-api-pre-r538・/home/ubuntu/r538-stage(3.8G)・/root/r532-hold・/root/r537-hold。片づけは別に諮る。
- store_r538 build は親の dir を作らない(1 回目は親が無くて止まった)。
- 古い post_r532.py の「ほかの事故の sha256」は v15 より前の値なので、v15 の後は使えない。対応表 v15 と比べる。

**Why:** 次の V2 の作業(デモ・合言葉 541・C・信号場)は、この後の姿が前提になる。
**How to apply:** coord の決めた順は デモ(追補 544・tkb 9b63df7b0・/v2/demo・今の IP の組だけ・2027-01-31 まで)→ 合言葉 541 → C → 信号場の語尾(rkb の 1 か所化の案 0026 の返事も)。デモは偽の nginx で試してから rev・uix の点検へ。[[r370-fed-l1-u-a3]] [[v2-origin-word-structure]]
