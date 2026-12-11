---
name: reads-on-subscription
description: AI の読みは Bedrock を避け、coord のセッションの補助のエージェント(サブスクリプション)で行う。独立性の低下は甘受(決254)
metadata:
  node_type: memory
  type: feedback
  originSessionId: fdc4c948-da33-4847-b9a6-04212d37500d
  modified: 2026-12-11T05:59:00.438Z
---

AI の読み(区画・形・位置・名)は、別の過程の `claude -p`(read_tiles.py)を使わず、coord のセッションの中の補助のエージェント(`.claude/agents/` の Read だけの定義)か coord 自身で行う。

**Why:** 利用者が Bedrock のトークンの消費を抑えたい(2026-12-11・決254)。CLAUDE.md や会話の前提が混ざる事(情報のコンタミ)は甘受すると明言された。

**How to apply:** 計画を立てる時に、読みの経路をサブスクリプション側にする。2 回の独立の読みは別々の補助のエージェントで行う。新しい定義はセッションの起こし直しの後に効く([[subagent-definitions-and-records]])。使用量は subagents/ の記録で数える。
