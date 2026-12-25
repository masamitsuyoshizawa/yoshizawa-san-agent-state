---
name: amp-background-no-notify-left-container-up
description: Bash の中で & を付けて後ろへ回した仕事は、終わっても知らせが来ない — 12-19 に iso-b を 17:17〜22:32 起こしたままにした。後ろの仕事は run_in_background で回し、起こした容器は止める所まで同じ台本に入れる
metadata:
  type: feedback
---

2026-12-19 17:1x、封じる側の KN の測りを、前の Bash の中で `( ... ) > log 2>&1 &` で後ろへ回した。run_in_background と違い、終わっても知らせが来ない。17:17 に済んでいたのに、次に気付いたのは 22:31 で、rev の隔離の写し neo4j-r370iso-b を 5 時間あまり起こしたままにした(LOCKS の予約は約 1 時間・その間の接続は 0・前後の digest は同じ)。

**Why:** 知らせの来ない後ろの仕事は、待つ側が忘れる。借りた資源(他の担当の容器)を起こしたままにすると、LOCKS の約束を破る。

**How to apply:** 後ろの仕事は必ず run_in_background で回す(& を使わない)。容器を起こして使う時は、起こす・使う・後の digest・止める、を 1 つの台本にまとめ、止めるまでを後ろの仕事に入れる。関連 [[watcher-must-terminate]]
