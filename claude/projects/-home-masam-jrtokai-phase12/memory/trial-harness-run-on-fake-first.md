---
name: trial-harness-run-on-fake-first
description: 回数に上限のある本物の試しの台本は、本物の前に偽の相手で端から端まで通す(L1 の起動 3 を台本の TypeError で失った)
metadata:
  type: feedback
---

数に上限のある本物の起動(サブスクリプションの claude -p など)を使う試しの台本は、**本物で回す前に、偽の相手で端から端まで通す**。部品の試験が通っていても、台本の中で部品を包む関数(観測のための monkeypatch など)は試験されていない。

**Why:** 2026-12-03 に、決370 L1 の起動 3(rev の条件付き合格は起動 3 まで)を、台本の中の check_init を包む関数が、部品に足した引数 cwd を受けずに TypeError で止まって失った。本文は 0 バイトで済んだが、観測は 0・起動 4 に coord の許しが要った。

**How to apply:** 部品の口(引数)を変えたら、それを包む台本も直し、偽の CLI(tests/fake_claude.py を版の名の実体 + 繋ぎで置く)で正常と食い違いの両方を通してから本物を回す。[[r370-fed-l1-u-a3]]
