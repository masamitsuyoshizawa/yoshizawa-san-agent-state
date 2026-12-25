---
name: sat-layout-continue-all-launch-env
description: rev の SAT 原書式版の送り(sat1217/layout の continue_all.py)は、本体の venv と環境の値 S・F をそろえて起こす。足りないと束を作る前に止まる
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-19T09:08:25.924Z
---

rev の私有の置き場 `knowledge_kb_v8/data/private/rev/sat1217/layout` の continue_all.py は、起こした時の Python(sys.executable)で、sat.py・layoutpack.py・monitor.py を回す。起こす時に要る物は 3 つ。

- Python: 本体の木の venv `/home/masam/jrtokai-phase12/venv/bin/python3`。layoutpack.py が読む pack.py は fitz(PyMuPDF)を使い、/usr/bin/python3 には fitz が無い。
- S: `/home/masam/jrtokai-phase12-coordx/knowledge_kb_v8/data/private/coordx/sat_v2_20261216/sandbox_1202`(sat.py が読む target.json の置き場。親の checks.json の sha16 は 83d11b4453d4a50e)。
- F: `/home/masam/jrtokai-phase12-pla/knowledge_kb_v8/data/private/pla/full370`(pack.py が読む map8410.json の置き場・sha16 2bf624a7ef87f8c4)。

2026-12-19 の決370 追補 410 で、fed が rev の代役をした時の事。fed は /usr/bin/python3 と S だけで起こした。そのため 18:05 に layoutpack.py が落ちて止まった(何も送っていない)。18:07 に、上の 3 つをそろえて起こし直した。

**Why:** rev の記録には、起こし方の Python と F が書かれていない。子の台本は stderr を捨てるので、auto.log には `STOP AssertionError [50, 36, 8]` しか残らない。

**How to apply:** continue_all.py か resume の台本を起こす前に、次を確かめる。
- 上の Python で pack を import できる事。
- S と F を渡している事。
- 束の選びを、書かない形で先に照らす事。

関連: [[watcher-must-terminate]]。
