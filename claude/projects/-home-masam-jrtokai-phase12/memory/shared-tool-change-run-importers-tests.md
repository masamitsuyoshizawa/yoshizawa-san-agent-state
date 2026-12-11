---
name: shared-tool-change-run-importers-tests
description: 道具を替えたら、その道具を import する別の道具の試験も回す(A4 の門の後に名の表の試験 37 が止まっていたのを 2 便後に見つけた)
metadata:
  type: feedback
---

道具 X を替えた時は、X の試験だけでなく、**X を import して呼ぶ道具の試験も全部回す**(`grep -l "import X" test_*.py` と、X を呼ぶ道具の試験)。

**Why:** 2026-12-11、A4 の入力の道具に伏せ直しの門(00dabea92・f370cafa1)を足し、A4 の試験 33/33 で rev に出した。名の表の試験(test_r370_a1_name_table_bkb)は A4 の入力の build を呼ぶが回しておらず、合成の束に版の記録が無いので止まっていた。2 便後(場所の名の一覧の時)に気づき、55234647b で直して rep に訂正を書いた。

**How to apply:** rep に「試験 N/N」と書く前に、替えたファイルの名で `grep -ln "<モジュール名>" knowledge_kb_v8/scripts/bkb/test_*.py accident_kb_v7/scripts/test_*.py` を引き、出た試験を全部回して数を書く。[[shared-part-change-compare-with-passed-version]] と同じ類。
