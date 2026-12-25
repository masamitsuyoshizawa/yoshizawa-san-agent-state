---
name: v2-write-path-rehearse-same-shape-20261225
description: V2 へ貼ってもらう行は、V2 と同じ形(読むだけの DB・0700 の置き場・root でない者)で貼る字のまま試してから頼む(12-25 に 2 度止まった)
metadata:
  type: feedback
---

12-25 に、利用者に貼ってもらった行が 2 度止まった。(1) 図面の C の足しは、V2 の C の写しが「読むだけ」の設定で起きていて書けなかった。(2) B の置く段は、root でない者が 0700 の置き場へ cd して止まった。どちらも替わった物は 0。

**Why:** 手元の試しが、書ける写しと偽の ssh で、V2 と形が違っていた。coord も台本を読んで見落とした。利用者に貼り直しの手間を掛けた。
**How to apply:** 頼む前に、`cd …` が `sudo sh -c` の中に在るか・書く先の DB が読むだけの設定でないかを見る。箱の試しは fed の deploy/kg_api_v2/sudo_rig/rig_sudo.py。戻しの行も同じ形で通す。V2 の C には施設の台帳 2,461 節が在り、手元の C の dump は載せられない。関連: [[v2-staging-needs-user-approval]] [[r568-diagram14-ckb]]
