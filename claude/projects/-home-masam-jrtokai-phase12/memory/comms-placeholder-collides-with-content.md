---
name: comms-placeholder-collides-with-content
description: "連絡文を書く Python の置き換えの字は、本文に出ない形(@@DATE@@)にする — \"DATE\" は HAS_CANDIDATE_CAUSE の中にも在る"
metadata:
  node_type: memory
  type: feedback
  originSessionId: f66ad1a4-1f43-45dd-a656-88be5e46f48b
  modified: 2026-12-22T07:23:56.058Z
---

連絡文を書く台本は、本文を書いてから日時の置き換えをする。その目印の字は、本文に出ない形(`@@DATE@@`)にする。素の `DATE` を `.replace("DATE", d)` で置き換えない。

**Why:** 2026-12-22 の rep 1620 で、本文の関係の名 HAS_CANDIDATE_CAUSE の中の「DATE」まで日時に置き換わった。bkb が気付いた。同じ形の名は、ほかにも在る(TWIN_CANDIDATE・UPDATE・VALIDATE など)。

**How to apply:** 新しく書く連絡文の台本は `@@DATE@@` の目印にする。書いた後は「消えては困る語」に加えて、`[A-Z_]2026-` の混ざりが無いかを grep で照らす。[[comms-filename-from-listing]]
