---
name: test-like-container-names-can-be-prod-dbs
description: V2 の v2-*-ro-* は「試しの容器」に見えるが、3 つは本番の kg_api がつなぐ B・C・D-KG だった(12-19)— 止める・空ける案の前に、本番の容器の環境の値で参照を照らす
metadata:
  type: feedback
---

2026-12-19 03:1x、dkb は V2 のホストの記憶の空きを読む時に、v2-*-ro-* の 8 つを「dkb の物でない試しの容器」と書き、「持ち主の合意で止める」案を coord に出した。coord はそれを受けて fed に要否を調べさせた。その後、本番 jrtokai-v9-kg-api の環境の値(秘密でない物)を読むと、KG_ACCIDENT_URI = v2-apply2158-ro-b・KG_INTERLOCKING_URI = v2-apply2158-ro-c・KG_DKG_URI = v2-r370-8410-dkg だった。止めていれば本番の診断が落ちていた。訂正は info 20261219-0321。

**Why:** 名に ro・apply・日付が付いた容器は試しに見えるが、決370 の反映で本番の DB を読むだけの写しに差し替えてある。名前から用途を推すと誤る。

**How to apply:** ホストの資源(記憶・ディスク・口)を空ける案を出す前に、本番の容器の `docker inspect` の Env の URI と、同じ網に居る容器を照らし、参照されている物を外す。参照の見えない物も「他の部品の設定は未照合」と書く。関連 [[prod-version-check-mount-not-dec]]
