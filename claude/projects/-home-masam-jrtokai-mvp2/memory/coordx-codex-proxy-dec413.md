---
name: coordx-codex-proxy-dec413
description: 決413 で coord の代役は coordx(Codex)・会話のメッセージは届かないので、知らせは連絡文(main)で出す(2026-12-14)
metadata:
  type: project
---

2026-12-14、利用者の指示(決413)で、coord の仕事は代役の coordx(Codex)が担う。coord(Claude)は手を止めている。

**Why:** Codex の窓には SendMessage が届かない。
**How to apply:** coord への知らせは、連絡文を書いて acc の枝にコミットする(coordx が main に取り込む)。宛先は coord のまま。coordx の req(例 20261214-1434)は coord の req と同じに扱う。coord が戻ったら SendMessage に戻す。関連: [[acc-qa-eval-audit-plan]]
