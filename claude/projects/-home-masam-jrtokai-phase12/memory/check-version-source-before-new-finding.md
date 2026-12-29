---
name: check-version-source-before-new-finding
description: PDF や DB で「新しい誤り」を見つけた時は、報告の前に、その版の source.json と過去の便で、わざとした物でないかを照らす(12-29 の実例)
metadata:
  type: feedback
---

黒の外に字が残る 3 事故を新しい漏れとして報告し、coord が利用者に作り直しの許しまで取った。実際は 12-26 に許し(追補 606 の 5)を受けて黒を狭めた 3 件(版 18.1・fix_v18_under / fix_v19_3)で、検査にも合格していた。

**Why:** 誤った説明で許しをもらい、直した物を元に戻しかけた。
**How to apply:** ①どの版から在るかを版ごとに測る ②その版の source.json の why を読む ③docs/comms を探す、の 3 つを、報告の前に行う。「訳」は、コードか記録で見た物だけを書き、数からの推定なら「推定」と書く。関連 [[r509-pdf-unmask-bkb]]
