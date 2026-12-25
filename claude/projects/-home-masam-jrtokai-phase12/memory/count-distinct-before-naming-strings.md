---
name: count-distinct-before-naming-strings
description: 字の形(「駅」で終わる等)で「名を含む」と書く前に、何種あるか(distinct)を数える。決まった字なら名ではない
metadata:
  type: feedback
---

2026-12-20 の rep 1914 で、station_assign_json の rule が 2,153 件とも「駅」で終わることから、「rule の中の駅の名」と書いた。実際の rule は決まった字の 2 種だけで、駅の名は含んでいなかった。rep 2003 で訂正した。

**Why:** 件数と字の終わりだけを見て中身を推した。種類が 1〜2 なら決まった字で、名の欄ではない。

**How to apply:** 欄の中身の型(名か・決まった字か・id か)を書く前に、種類の数と字の形(数字・かな漢字の並び)を一緒に数え、2 つを合わせて判じる。関連 [[report-counts-with-scope]]。
