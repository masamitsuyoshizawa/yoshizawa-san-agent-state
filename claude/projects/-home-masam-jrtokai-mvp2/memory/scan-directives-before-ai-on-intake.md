---
name: scan-directives-before-ai-on-intake
description: 新しい資料の受入では、AI に渡す前に directive_scan.py files を回す(決461 の H2・2026-12-22)。終了の値 1 は当たり無しではない
metadata:
  type: project
---
新しい資料の受入の時、読み取りの AI に渡す前に、AI への指示に見える字を探す(決461 の H2・利用者の承認・2026-12-22・dcr と dgr が回す)。

命令: `~/jrtokai-phase12/venv/bin/python -I scripts/agent/directive_scan.py files <書き出しのファイルか置き場>`

**Why:** 読み取りの指示文は、資料の中の指示に従わない決まりをまだ持たない(次に版を上げる時に 1 文を足す・決459 の B5)。3 回の一致では防げない。

**How to apply:**
- 終了の値(kgb fadb6b98 から): 0 = 当たり無し・3 = 当たり在り・1 = 読めない物が在る・4 = 両方。0 の時だけ「当たり無し」と読む。
- 当たりは原文を変えず、人が見て決める。それまで AI に渡さない。
- fadb6b98 から、行の折り返しと字の間の空白で切れた語も、頁ごとに詰めた字で探す(dcr が合成の 2 つの形で確かめた)。それより前の版では当たらないので、回す前に木に fadb6b98 が在るかを見る。
- 見つからない物: 言い換え・画像の中の字(AI が書き写した後の字にも当てる)・.csv など型の違うファイル。
- 今ある資料は、2026-12-22 に両方の形で当たり 0。関わる物: [[dcr-bedrock-reads-need-per-run-cap-dec449]]
