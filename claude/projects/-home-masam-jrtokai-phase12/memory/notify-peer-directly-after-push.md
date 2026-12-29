---
name: notify-peer-directly-after-push
description: 担当どうしの便は、push と同じ手番で、宛先の担当へ SendMessage で直に 1 行知らせる(追補 691・2026-12-29)
metadata:
  type: feedback
---

担当どうしの便(req・rep・dec)は、push したら同じ手番で、宛先の担当へ直に 1 行知らせる。返事を closed で書いた時も同じ。rev と uix への頼みは、今までどおり coord へ。

**Why:** 2026-12-29 16:56 の rkb への返事を、便だけで済ませて知らせなかったので、rkb が 19:44 まで気づかずに待った。
**How to apply:** push の後に SendMessage を必ず組にする。ほかの担当の返事を待って手を止める時は、coord に「何を・誰から」を 1 行送る。関連 [[r689-next-version-screen-tkb]]・[[route-questions-to-coord]]
