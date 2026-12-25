---
name: kgb-8747-restart-procedure
description: 手元 8747(デモ)の立て直し方・起動の命令と環境は data/private/kgb/tools/demo8747/ に写した・KB_STAFF_USERS=staff を足す(2026-12-22・kgb)
metadata:
  node_type: memory
  type: project
  originSessionId: 85f25ae1-06b2-4f77-8b2b-5e740c5782d5
  modified: 2026-12-22T03:15:05.581Z
---

手元の 8747(デモ・kgb の木で走る)は、kgb のセッションの裏の仕事として立てている。セッションを立ち上げ直すと止まる事がある。

立て直し方(kgb の木で):
- 起動の命令と環境: `/home/masam/jrtokai-mvp2/data/private/kgb/tools/demo8747/cmd8747` と `env8747`(scratchpad から 2026-12-22 に写した・600・鍵は入っていない)。
- `mapfile -t CMD < …/cmd8747; env -i $(cat …/env8747 | tr '\n' ' ') KB_STAFF_USERS=staff "${CMD[@]}"` を裏で回し、`/demo/ready` が true になるまで待つ(約 1 分)。
- KB_STAFF_USERS=staff は、評価の一覧(決457)で合成の社内用 ID を試す為。東京は compose で BASIC_AUTH_USER を渡す。
- 止める時はポートの番号で pid を取って kill(pkill の型は使わない・[[pkill-pattern-matches-own-shell]])。

**Why:** scratchpad は再起動で空になる([[scratchpad-is-wiped-on-reboot]])。12-20 の再起動の後は、走っている物から命令を取り直した。

**How to apply:** 8747 が止まっていたら、上の命令で立て直し、題(v3.5 以降)を確かめてから coord に一言。実の AI の通しは dec の回の数と上限の後だけ([[demo-walkthrough-ai-runs-need-dec-cap]])。
