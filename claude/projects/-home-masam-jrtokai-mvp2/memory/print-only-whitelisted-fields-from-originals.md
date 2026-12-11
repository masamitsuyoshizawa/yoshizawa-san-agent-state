---
name: print-only-whitelisted-fields-from-originals
description: 原本の欄を端末に出す時は、名を含まないと分かっている欄だけを名指しで出す(正規表現で欄を探して値を出さない)
metadata:
  type: feedback
---
原本(伏せの前)の文書のプロパティや表の欄を調べる時は、出す欄を名指しの白リスト(created・modified・revision など)に限り、正規表現で欄の名を探して値を出さない。値を出す前に、欄の名がリストに在るかを照らす。

**Why:** 2026-12-11、dcr が事例報告 2 本の版を比べる時に、modified を正規表現で探し、欄の名 last_modified_by に当たって、伏せの前の人の名 1 つを端末に出した。Claude Code の画面に出るのは LLM に送るのと同じ(CLAUDE.md §2)。

**How to apply:** 原本や伏せの前の中間物を読む道具の print は、件数・日付・番号だけにする。欄を探す時は、欄の名の完全な一致で選ぶ。関係: [[shape-check-prints-keys]]
