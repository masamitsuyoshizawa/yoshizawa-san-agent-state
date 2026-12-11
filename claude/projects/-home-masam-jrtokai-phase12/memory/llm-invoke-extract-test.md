---
name: llm-invoke-extract-test
description: app.py の llm_invoke に名を足したら kg_api/kb/scripts/test_input_digest.py も回す(切り出して回すので NameError で落ちる)
metadata:
  type: feedback
---
app.py の llm_invoke に新しい名(定数・関数)を足したら、`kg_api/kb/scripts/test_input_digest.py` も回す。

**Why:** この試験は llm_invoke の字を切り出して別の名前空間で回すので、足した名が切り出しの名の一覧に無いと NameError で落ちる。決371 の f7c0e8bb9(fed)で KG_LLM_GUARD を足した時に落ち、C の G0 が止まった(ckb が発見・coord が直して main へ・2026-12-11)。

**How to apply:** llm_invoke・その周りを触る変更では、agent の試験に加えてこの試験を回し、外れたら切り出しの名の一覧に足す。
