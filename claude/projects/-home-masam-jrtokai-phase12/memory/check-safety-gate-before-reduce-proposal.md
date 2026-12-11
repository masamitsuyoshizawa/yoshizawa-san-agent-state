---
name: check-safety-gate-before-reduce-proposal
description: 人に問う数を減らす案(機械で閉じる範囲を広げる案)を出す前に、安全の型の門(approve.py の human_seen)など、機械で閉じてはならない決まりを照らす(2026-12-11 の案 1 の訂正)
metadata:
  type: feedback
---

機械で閉じる範囲を広げる案を出す前に、機械で閉じてはならない承認済みの決まり(安全の型 recovery_safety は人が見た物だけ = approve.py の human_seen・read_api・write の 3 か所)を grep で照らし、案の表に入れる。

**Why:** 2026-12-11、回 B の 99 問を減らす案 1 で S1(安全の型)の群を代表で閉じるとし、利用者が選んだ後で、実装の試験で門が APPROVAL_STALE:human_seen で止めて誤りが分かった。最初の問いが 56 → 66 に変わり、利用者の確かめのやり直しが要った。

**How to apply:** 案の前に `grep -n human_seen knowledge_kb_v8/scripts/tacit/*.py` と b_triage の docstring の「機械では閉じない」を読み、閉じられない群を数から外して出す。[[count-binding-consumers-before-rewrite]] [[tkb-round0-design-state]]
