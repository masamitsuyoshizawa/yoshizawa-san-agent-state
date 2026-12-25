---
name: vacuous-pass-check-measured-list
description: 束を集めて測る試験は、束が無くても「合格」になる。作り直しの後は束の数を数え、試験の出力の「測った束の一覧」を見てから合格と書く
metadata:
  type: feedback
---

2026-12-21 に、作りの台本の 1 行の続き(\\)の後ろに注記を書いて壊した。そのまま `rm -rf` の後に合成の束を作り直したので、作りに失敗し、空の置き場をコミットした。最初の画面の試験(test_crop_sets_first_screen)は、git の中の束を集めて測る形なので、ckbcrop が無いまま「1 passed」になった。

**Why:** 集める形の試験は、対象が 0 でも外れ 0 で通る。作りの失敗を grep で切った出力が空でも、気付きにくい。

**How to apply:**
- 作りの台本を直したら、`py_compile` を通してからコミットする。
- 作り直しの後に、束のファイルの数を数える。
- 試験は `-s` で「測った束の一覧」を出して、自分の束が入っている事を見てから合格と書く。

関連 [[empty-set-is-subset-of-anything]]・[[r411-equipment-layers-ckb]]。
