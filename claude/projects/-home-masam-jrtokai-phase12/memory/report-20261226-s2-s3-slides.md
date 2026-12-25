---
name: report-20261226-s2-s3-slides
description: 12 月末の報告書「故障原因提案AI改良および車両PoC」の (2) 事故事例・(3) MCP のスライドは phase12-coord が作る — 台本の S2・S3 の名と形を替えない(mvp2-coord が import して組み込む)
metadata:
  node_type: memory
  type: project
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-22T02:10:27.675Z
---

2026-12-22、利用者の指示で mvp2-coord から頼まれ、報告書の (2) 事故事例の拡張・検索精度向上(18 頁)と (3) MCP サーバー構築(10 頁)の初版を作った。置き場は git の外 `/home/masam/jrtokai-phase12/knowledge_kb_v8/data/private/coord/report_20261226/make_report_s2_s3_20261222.py`(出す物は同じ置き場の pptx)。mvp2-coord の `make_report_combined_20261222.py` が、この台本の `S2`・`S3`(部ごとの関数の並び・None で外す頁)を import して作業版に組み込む。数は 12-22 時点で、12-25 時点への差し替えは利用者の判断を待つ。日程 = 12/26 初稿・12/30 提出。件数の注記は仕様書 PDF の約 3,700 件が元(追補 437)。

**Why:** 組み込みは import なので、関数の名や S2・S3 の形を替えると mvp2 の側が壊れる。

**How to apply:** 直す時は関数の中身だけを替え、S2・S3 の並びと None の位置は保つ。直したら mvp2-coord に知らせる(向こうが作り直す)。材料は dkb rep 20261222-1027・bkb 1027・1035・fed 1035。12-22 夜に第 2 版(利用者の指示: 各頁に図・(4) の形に寄せる)。数の注意: MCP から使う操作は 21(+ cypher の一部 1・22 と書いたのは誤り)・P2 の滝は凍結の作り 290 → 318(本番の作りは 288 → 319)。
