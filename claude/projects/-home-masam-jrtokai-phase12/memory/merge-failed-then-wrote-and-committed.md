---
name: merge-failed-then-wrote-and-committed
description: main の取り込みが競合したのに、同じコマンドの続きで連絡文を書いてコミットし、LOCKS.md に競合の印を残した(2026-12-05)
metadata:
  type: feedback
---

2026-12-05 17:09、dkb は `git merge -q --no-edit main 2>&1 | tail -1; python3 …(LOCKS.md と連絡文を書く); git add …; git commit` を 1 つのコマンドで回した。merge は LOCKS.md で競合したが、`tail -1` で終了コードが消え、続きの書き込みとコミットが走り、競合の印ごとの合わせのコミットになった(すぐ d4eb1f979 で直し、両方の版を復元できる事を照らした)。

**Why:** 競合の印は索引も道具も通ってしまい、他の担当の枝へ広がる(2026-09-19 の 5 件と同じ形)。
**How to apply:** 取り込みは単独のコマンドで回し、`git diff --name-only --diff-filter=U` が空な事を見てから書く。続けて書く時は `git merge … || exit 1` とし、`| tail` で終了コードを隠さない。関連 [[rename-conflict-leaves-markers]]
