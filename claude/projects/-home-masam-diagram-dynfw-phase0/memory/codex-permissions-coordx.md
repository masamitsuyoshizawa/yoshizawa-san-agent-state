---
name: codex-permissions-coordx
description: Codex(icx・rev・coordx)は coord の管理を除き Claude Code と同じ権限(顧客の資料を開く事を含む)。coord の代役 coordx を用意(決255)
metadata:
  node_type: memory
  type: project
  originSessionId: fdc4c948-da33-4847-b9a6-04212d37500d
  modified: 2026-12-14T05:25:22.685Z
---

2026-12-14・決255: Codex のセッションは、coord の管理(main への取り込みと push・INBOX と索引の配り・dec と諮り・LOCKS の裁き・ai-hub の reset・共通の置き場への push・スキルの正本の改め)を除き、Claude Code のセッションと同じ権限を持つ。顧客の図面と data/ も開いてよい(決118 §4.3・決128 §2.2 を改めた・利用者の判断・セキュリティ対策は利用者)。iag は除く。

**Why:** 利用者の指示。coord がトークンの残りで使えない時に、Codex の coordx(`../diagram-dynfw-phase0-coordx`)が代役を担うため。

**How to apply:** coord は区切りごとに `docs/COORD_STATE.md` を書き直す(代役への引き継ぎ)。coordx が働いた後に戻ったら、coordx の枝を取り込み、覚えと索引を整える。代役の手順は `docs/運用_coord代役_codex_20261214.md`。
