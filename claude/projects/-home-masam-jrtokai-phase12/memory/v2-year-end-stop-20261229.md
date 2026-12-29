---
name: v2-year-end-stop-20261229
description: V2 の EC2 は 2026-12-29 00:00 に年末の自動停止で止まった・自動の再開は 2027-01-04 00:00・外は 504
metadata:
  type: project
---

V2 の台(名 jr-central-v2)は、2026-12-29 00:00:12 に EventBridge Scheduler の年末の予定で止まった(確定・CloudTrail)。予定は 12-25 15:48 に作られ、ほかに 8 台(jr-central・jr-central-agent など)も同じ時に停止。自動の再開は 2027-01-04 00:00。停止の予定は 1 回だけ。V1 の台は名 jr-central と見る(推定)。

**Why:** 夜の間、確かめずに「公開中のデモはそのまま使えます」と利用者に何度も書いて、誤りだった。

**How to apply:** 「使えます」と書く前に外からの返り(demo/ の 200)を 1 回見る。504 と ssh の時間切れがそろったら、まず台の状態と自動の予定を読む。起こすのは利用者の許しの後。起き直すと試しの箱と受付は消え、aa365-reader は起きない恐れ。関連 [[r678-agent-version-published-coord]] [[coord-runs-v2-lines-after-approval]]
