---
name: pla-codex-real-data-allowed
description: pla(Codex)は 2026-12-14 から実データ(伏せた後の物)を読み、LLM を呼ばない分析の台本を回してよい(利用者の指示・決364 追補 284・AGENTS.md §B 2-1)
metadata:
  node_type: memory
  type: project
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-14T03:01:18.966Z
---

利用者の指示(2026-12-14): Claude Code のトークンが高いので、Codex に実データを見せ、開発での Codex の割合を上げる。推論 KB の実証は pla が直に行う。

範囲(coord が AGENTS.md §B 2-1 に書いた): 読んでよい = 本体ツリーの knowledge_kb_v8/data/private/・accident_kb_v7/data/ の伏せた後の本文・抽出の成果・評価の問いと応答と判定・正解の札・索引・写しの作業の置き場 / 読まない = 伏せの補完辞書・名の表・NER の語・原本・伏せる前の本文・.env・資格 / 書く = 自分のツリーの knowledge_kb_v8/data/private/pla/ / 実装 = LLM を呼ばない分析の台本を knowledge_kb_v8/scripts/pla/ / DB に繋がない・書かない / 連絡文は数と型と ID の形だけ。

**How to apply:** 推論 KB などの実データの実証は、Claude のセッションより先に pla に頼む(req に「実データの実証」と明示)。伏せる前の物と人の名は今も渡さない(広げるのは利用者の指示の時だけ)。rev・agy は従来どおり(agy は合成の見本だけ)。関連 [[why-reasoning-kb-r364]] [[route-questions-to-coord]]
