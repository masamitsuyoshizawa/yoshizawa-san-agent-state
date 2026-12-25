---
name: no-full-suite-rehearse-guard-20261225
description: test_rehearse_guard_point.py は 12-25 に直った(dkb 63a399b74)。その版を取り込んでいない木では、正本の口 18781 を拒まず全節点を消すので回さない
metadata:
  type: project
---

2026-12-25 に coord から急ぎの知らせ。test_rehearse_guard_point.py は、渡された DB の全部の節点を消す作りで、今の B の正本の口 18781 を拒まない(被害は無し)。

**Why:** 試験の一括の実行で、正本を消す恐れが在る。
**How to apply:** dkb が「直した」と知らせるまで、この試験も、bkb の試験の一括も回さない。1 本ずつ名を指定して回す。口の判定の弱い道具はほかに 3 つ在り、1 つは bkb の canonical_fix_acceptance.py。dkb が示す形(許した写しだけを受ける)に合わせ、別のコミットで直す。関連: [[b-canonical-8410-dkb]]

**12-25 16:41 の状態(dkb):** 4 本の試験を共通の守り `accident_kb_v7/scripts/scratch_db.py`(許した一時の容器だけ・消すたびに容器と節点の数を見直す)に寄せた。63a399b74 まで要る(4393b520b だけだと X13 で工程が止まる)。止めの解除を知らせるのは coord。流すファイルの側に消す文が在る物(kb_demo_v6 の load_v5.py・run_cypher.py、build_v6_from_pdf.sh)は ckb の直し待ち。中身を消す新しい試験は、この部品を使う。
