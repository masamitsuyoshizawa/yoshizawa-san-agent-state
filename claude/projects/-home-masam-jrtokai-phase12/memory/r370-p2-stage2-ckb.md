---
name: r370-p2-stage2-ckb
description: 決370 追補 406 P2 第 2 段で ckb は各案の点検役・封じる側の問いは開けない・調整用の物差しは --out で自分の置き場に
metadata:
  node_type: memory
  type: project
  originSessionId: 9a237605-0d32-4e51-830d-0103b0cb8ee4
  modified: 2026-12-19T06:57:35.969Z
---

決370 追補 406(dec 20261219-1547・利用者 2026-12-19 = 性能向上を続ける)で P2 第 2 段が始まった。ckb の役は rkb(票の式)・bkb(検索)・dkb(物差しの封じ)の各案の点検。

- 封じ(dkb info 20261219-1553・枝 dkb 8a1213993): 種 r370-p2-stage2-seal-20261219。調整用 = K0 398・K1 1,315・KN 346 / 封じる側 = K1 1,343・KN 335。分けた写し = git 外 p2_k0_20261218/stage2_seal/(meta.json sha16 1687b4f0e02f2dc5 = 12-19 15:5x の版)。
- **点検で封じる側を開けない。** 調整用の ID は道具 `r370_p2_stage2_seal.SEAL.ids("tune")` から読む。封じる側の写しを道具の外から読まない。開けるのは段の終わりに 1 回、coord の dec の後だけ。
- 調整用の物差し r370_p2_stage2_measure.py(48e1bc018cda8bf5 = dkb 8a1213993 の版)は、既定の書き先が dkb の置き場 stage2_measure/。再現で回す時は必ず `--out` で ckb の scratchpad を渡す([[redirect-all-write-targets-before-rerun]])。
- 基準(凍結の作り): K0 222・K1 387・KN 188。採る条件 = 封じた側で偶然を引いた純増 +1% 以上・悪化が改善の半分以下・K3 が下がらない。LLM は使わない。

**Why:** 過学習の守り。点検者が封じる側を見ると、段の終わりの 1 回の判定が意味を失う。
**How to apply:** 第 2 段の点検の依頼が来たら、まずこの制約で手順を組む。前段の経過は [[r370-p2-r1-rkb]]。
