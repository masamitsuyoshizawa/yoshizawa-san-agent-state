---
name: rehearse-admin-release-deletes-labeled-containers
description: rehearse_env の --admin-release と --finish-session は、予約の容器のうち札 rehearse.id が予約の id と同じ物を docker rm -f -v で量ごと消す — 「予約を外すだけ」と思って回すと写しが消える(2026-12-20)
metadata:
  type: feedback
---

予約を外す前に、予約の containers の札を docker inspect で照らす。残したい容器は名を一時に替えてから外し、名を戻す(名が無い容器は消さない = container_label が False)。

**Why:** 2026-12-20 に coord の dec(決370 追補 422)が「--admin-release で外す・写しの容器は消さない」と書いたが、写し neo4j-r370-copy-b・-dkg の札が予約の id と同じで、回せば量ごと消えるところだった。dkb が回す前に remove_resources を読んで止め、案 A(名を -hold に替える → 外す → 戻す)で、札・量の名・作った時刻・量の一覧が前後で同じのまま外した。

**How to apply:** 共有の道具の「外す」「終える」「片付ける」の口を回す前に、その口が呼ぶ片付けの関数を読み、消す物の一覧を出してから回す。dec の文言(消さない)と道具の動き(消す)が食い違えば、回さずに coord へ。関連 [[b-canonical-8410-dkb]]
