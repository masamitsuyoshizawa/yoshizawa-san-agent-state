---
name: mutant-orig-text-drifts-silently
description: 変異の試験の「元の字」は道具の直しで黙って外れる(review_kit で 13 個が働いていなかった・12-07)= 当たる事を普段の試験で照らす
metadata:
  type: feedback
---

review_kit の変異の一覧(tests/mutants.py)で、2026-12-07 に 13 個が働いていなかった。元の字が 0 か所 7(名替え app → top・tgt、値の直し 20vh → 16vh、右の欄の直しで行が変わった)・2 か所以上 6(目次の口を足して同じ照らしが 1 束の道と目次の道に 2 つ)。mutants.py は回した時に「当てられない」と出すだけで、普段の試験では見えなかった。直し = fed-mut 8cb85dbc1(2 か所の物は名指しの試験が通る道に前後の字で当てる)+ test_rk_mutants_apply.py(全部の変異の元の字がちょうど 1 か所・main の版では落ちる対照つき)。

**Why:** 変異は「試験が効いている」の証拠だが、外れた変異は生き残りとも数えられず、照らしが無いのと同じになる。
**How to apply:** 道具の行を替えたら、同じ便で変異の字も今の行に合わせる(test_rk_mutants_apply が落ちて知らせる)。同じ照らしを別の道に写した時は、変異をどちらの道に当てるかを決めて前後の字で 1 か所に。関連 [[review-screen-redesign-fed]]
