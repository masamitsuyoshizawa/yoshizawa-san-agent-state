---
name: redirect-all-write-targets-before-rerun
description: 他担当の台本を再現で回す前に、読み込む部品の書き先(WORK 等の定数)まで全部 scratchpad に替える
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9a237605-0d32-4e51-830d-0103b0cb8ee4
  modified: 2026-12-18T17:03:31.675Z
---

他担当の台本を再現のために回す時は、本体の OUT だけでなく、import する部品が持つ書き先の定数(例: r370_p2_stage1_combined の WORK・fetch が部品の写しを書く)まで grep で探し、全部を scratchpad に替えてから回す。

**Why:** 2026-12-19 に dkb の r370_p2_lam3_split.py を再現した時、OUT だけ替えたため、部品の fetch が dkb の置き場 p2_k0_20261218/stage1_combined/ の rkb_vote.py・bkb_r2.py を書き直した(中身は同じ版だったが、他担当の置き場に書いた落ち度として rep 0203 で申告した)。

**How to apply:** 回す前に `grep -n "WORK\|OUT\|write_\|mkdir" <台本と import する部品>` を見る。替えにくい時は、一時の worktree の中で FROZEN 等の根も替えるか、回さずに数を別に組む。[[verify-sent-payload-not-source]]
