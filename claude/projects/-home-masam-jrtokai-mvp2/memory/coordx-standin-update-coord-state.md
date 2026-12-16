---
name: coordx-standin-update-coord-state
description: coord の代役 coordx(Codex)を用意した・coord は区切りごとに docs/COORD_STATE.md を書き直す・Codex は coord の管理を除き担当と同じ権限(決413・2026-12-14)
metadata:
  node_type: memory
  type: project
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-12-14T05:18:52.658Z
---

利用者の指示(2026-12-14・決413): Codex のセッション(rev・coordx)に、coord の管理を除き Claude Code の担当と同じ権限を与える(セキュリティ対策は利用者)。coord がトークンの残りで使えない間は、Codex の coordx が代役を担う(phase12-coordx にならった)。

- 作業の木 `~/jrtokai-mvp2-coordx`(ブランチ coordx)・AGENTS.md の共通 0 と §D・手順 `docs/運用_coord代役_codex_20261214.md`・引き継ぎ `docs/COORD_STATE.md`・.ai-hub.json の agents.coordx。
- agy(Antigravity)は対象の外で、共通 2 の境界のまま。

**How to apply:** coord は区切りごと(大きな決め・載せ替え・1 日の終わり)に `docs/COORD_STATE.md` を書き直してコミットする。戻った時は coordx の枝を取り込み、COORD_STATE の代役の間の記録を読んでから続ける。rev への req に data/ を読む頼みを書いてよくなった。関連: [[ai-hub-enabled-dec178]]。
