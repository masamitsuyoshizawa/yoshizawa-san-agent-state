---
name: rescrub-check-uses-merged-supplement
description: A1 の版の伏せ直しの照らしは、その版の merged_supplement で数える(config の補完辞書で数えると承認済みの「名でない」の決めを残りと誤る)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3ec39d96-ff9c-471f-807d-b015427a444c
  modified: 2026-12-11T06:42:31.673Z
---

A1 の束の伏せは、束ごとの a1v/<版>/merged_supplement.json(承認済みの not_names の追加・場所の後ろの形の追加・縮めの除き)で当てている。照らしで config/masking_supplement_names.json(既定の表)を使って name_scrub で伏せ直すと、その決めが「残り」に見える。

**Why:** 2026-12-11 に bkb が、A4 の入力の残りを既定の表で数え「29 件」と rep した。利用者はそれを前提に「29 件を伏せ直して回し直す」と決め、fed は 29 件を飛ばし始めた。merged で数え直すと 28 件は決めどおりで、本当の残りは 1 件だった(rep 20261211-1542 で訂正して諮り直しを頼んだ)。

**How to apply:** A1 の版から作った本文の伏せ直しの照らしは、NAME_SCRUB_SUPPLEMENT にその版の merged_supplement を当てた別の過程で数える。既定の表で数えた値は、決めの材料に出さない。[[masked-v7-rescrub-before-llm]] の続き。

**12-11 の決め(案 C)**: A1 の伏せは 1 回通しのまま(A1 と A2 は替えない = A2_KEY_TOOL を緩めない)。守りは A4 の入力の道具の伏せ直しの門(00dabea92・merged でもう 1 度伏せて替わる件は送らない・名の表の戻しと門の当ての所は守る)。新しい束で A4 の入力を作ったら、門の外れ(rescrub_held_units)を束ごとに rep に書く。1 束 5 件以上なら案 A(版の key に mask_fixpoint)を諮り直す。
