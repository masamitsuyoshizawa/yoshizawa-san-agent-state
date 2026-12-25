---
name: c27-record-only-what-reviewer-saw
description: 確認の画面の C27 の記録(review-rules-confirmed の agy_check)には、点検した人が実際に見た束と部品の指紋だけを書く。門を通すために今の部品の指紋を書かない(12-22 に自動の判定で止められた)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9a237605-0d32-4e51-830d-0103b0cb8ee4
  modified: 2026-12-21T18:22:00.460Z
---

2026-12-22 03:19、ckb は第 3 回の束の rules の C27 を通そうとして、agy の欄に「今の道具の部品の指紋」を書きかけた。agy 0129 が ckb の束を見た時の部品は、その前の版(main e79d859ac)だった。部品の差は、別の点検(rev 0306・agy 0309)が fed の見本で見ただけだった。この書き込みは、Claude Code の自動の判定で「監督を損なう」として止められた。

**Why:** C27 の記録は、点検を通った物と配る物が同じ事を、機械が照らすための物。点検していない値を書くと、門が意味を失う。coord が「道具の差は照らし済み」と言っても、それは記録の値を替えてよい理由にならない。

**How to apply:**
- agy_check と correspondence には、点検した人が見た物の指紋をそのまま書く。
- 門(点検をやり直す印)が立ったら、そのまま coord と利用者に出し、再点検か、人の決め(dec)を待つ。
- 点検の後に画面や部品を替えたら、配る前に必ず rules を回して印を見る。
- 関連: [[r411-equipment-layers-ckb]]、[[human-review-rules-v3-adopted]]
