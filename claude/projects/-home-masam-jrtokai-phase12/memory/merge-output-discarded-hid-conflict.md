---
name: merge-output-discarded-hid-conflict
description: main の取り込みの出力を >/dev/null 2>&1 で捨てると、競合で止まった事に気付かず、次の git commit が取り込みを競合の印ごと閉じる
metadata:
  type: feedback
---

bkb は 12-03 から 12-04 まで、毎回 `git merge --no-ff --no-edit main >/dev/null 2>&1` で main を取り込み、そのまま連絡文を `git add docs/comms/ && git commit` していた。12-03 22:31 の取り込み(d54ffa613)で docs/comms/LOCKS.md が競合して止まったのに気付かず、次のコミットが取り込みを競合の印ごと閉じた。印は枝 bkb にだけ 1 日残り、12-04 に LOCKS を読んで見つけた(main には入っていない・両側の 4 行を残して 73321f540 で解いた)。

**Why:** 取り込みの出力と rc を捨てると、競合で止まった状態が見えない。止まった取り込みの中で `git commit` を打つと、競合の印の在るファイルもそのまま取り込みの結び目のコミットに入る。

**How to apply:** main の取り込みは rc を見る(`git merge --no-ff --no-edit main >/dev/null 2>&1 || { git merge --abort; echo 取り込みが競合で止まった; }` の形か、出力を捨てない)。連絡文のコミットの前に `git grep -l -E '^(<<<<<<< |>>>>>>> )' -- docs/comms/` が空である事を照らす。関連 = [[session-comms-worktree]]。
