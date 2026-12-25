---
name: pdf-v16-prep-fed
description: PDF の版 16 は 12-25 02:58 に V2 へ切り替え済み(全段 rc 0・postverify 全部合う・37 口の悪くなった 0)・戻しは ec2_pdf16 rollback・前の置き場は残す
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T17:14:24.847Z
---

**2026-12-25 02:58(利用者の 1 行)に V2 へ切り替え済み**: 源 /opt/pdf-v16/raw・前の容器 -pre-pdf16・戻しは `sudo python3 -B /opt/pdf16-switch/ec2_pdf16.py rollback`・/opt/pdf-v15/raw と /opt/bswap-r497/raw は残す(消すのは諮ってから)。止まりは長くて約 23 秒(推定・容器の記録なし)→ 次は外から 1 秒ごとに見張って実測する。

PDF の版 16(索引 sha16 cadba949b60a9e4e = 12-25 01:35 の版・5,443 件)を V2 に載せる台本は、coord が 61486eb6c の版で締めた(2026-12-25 02:2x)。残りは ckb の検査の合格と利用者の許し(coord が諮り中)。台にはまだ何も書いていない。

- 台本: deploy/kg_api_v2/pdf_v16/(538 の写し・本体 ec2_pdf16・run_pdf16・store_r538)・手順案 docs/設計_PDF版16のV2への載せ方_手順案_fed_20261225.md(改訂 1)。
- 私有の一覧: r370/pdf16/(manifest_v16.json sha16 d3457a00519ffa67・back_list.json a9f0cffeae7663bd・stage は版 16 の固いリンク)。
- 35 事故(道 34)は版 16 に無く、元の配布の版へ戻す。元の版の源は台の /opt/bswap-r497/raw(版 16 の組みまで消さない)。
- 外の照らしは verify_back35.py(承認の全桁の 3 つの入力を先に照らす)。

**Why:** ckb の検査で版 16 が替わる事が在り得る(coord 12-25)。
**How to apply:** 版が替わったら、索引・対応表・戻す一覧を作り直し、ec2_pdf16 の MANIFEST_SHA256・BACK_SHA256・数と、verify_back35・prep_back の全桁を替えて、その差分だけを coord に見せる。台への送り(手順 2〜6)は利用者の許しの後。529 の B の入れ替えとは別の回。関連 [[r538-pdf-v15-switch-fed]] [[r509-pdf-unmask-ckb]]
