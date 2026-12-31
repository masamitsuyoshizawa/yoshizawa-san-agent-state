---
name: r705-v2-set-dkb
description: V2 に載せる B の一式(位置入り)は 12-31 に手元で作り、ckb の照らしも合格。作り直しの台本と、main への取り込みの状態
metadata:
  type: project
---

- 一式 = 私有 r370 の bswap_r700_NOT_FOR_V2(12-31 15:12 の版・B c2d0ed15fc9f278b・dump 172 MB・sha256 の頭 8fe52e485949b4dc)。許しは追補 705(作る事まで)。**V2 への送りと載せは、別の許し。**
- 作る台本 = restore572_20261225/canon700/pack.py(sha256 の頭 a6a654a49b0f2c24)。元は F: の控えだけで、正本につながない。位置なしも値のファイル values_r700np.json で作れる。手順は docs/手順_V2に載せるBの一式_dkb_20261231.md。合成の通しは e2e.py(22 件)。
- 一緒に載せる物: 似た事故の索引の作り直し(bkb)・施設の口の B_DIGEST(fed)・再発の照合の部品 deploy/kg_api_v2/r700_rec_ext(75f255f90f7845c3)。
- 枝 dkb には 12-31 に main を取り込んだ。main へは、coord が「ファイルだけ」を入れる(固める版 bbedf3c13・利用者の答え待ち)。それまで accident_kb_v7 と kg_api を替えない。
- r529_copy/r15/canon/ver.py は、今の書く台本が使う。古い写しの片付けで消さない。

**Why:** 正本を次に直すと、この一式は古くなる。
**How to apply:** 正本を直した後は、控えと値のファイルを作り直してから pack.py を回す。終わりの値を見る時は `echo "$(basename x) rc=$?"` と書かない(basename の値になり、「落ちても 0」と誤って報告した)。関連: [[r686-links19-and-restore-dkb]] [[judge-tests-by-exit-code]]
