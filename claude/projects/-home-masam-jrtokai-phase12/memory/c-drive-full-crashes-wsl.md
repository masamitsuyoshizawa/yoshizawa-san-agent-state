---
name: c-drive-full-crashes-wsl
description: C ドライブが一杯になると WSL と Docker が一斉に落ちる(2026-12-24)。スワップは D へ移した。Linux の中で消しても C の空きは増えない(vhdx を縮める)
metadata:
  type: project
---

2026-12-24 22:04 に WSL の全部のプログラムが signal 7 で落ち、利用者が PC を再起動した。C の空きが 8.7 GB で、古いスワップ(Temp の下の swap.vhdx)が 50 GB に膨らんで残っていた(原因は推定)。

- 利用者の許しで: 古いスワップを削除・`.wslconfig` に `swapFile=D:\\wsl\\swap.vhdx`(控え `.wslconfig.bak-20261224`)・使い終わった worktree 17 個(枝は GitHub に在る)と uv・pip の控えを削除。
- Ubuntu の本体は `C:\Users\masam\WSL\Ubuntu\Ubuntu-oldpc.vhdx`(674 GB)。Linux の中で消しても縮まない。`fstrim` → `wsl --shutdown` → diskpart の compact が要る。
- いちばん大きいのは本体ツリーの `r370/pdf_unmask_20261224`(76 GB・1 版 約 3.7 GB)。古い版を消すのは bkb の確かめと利用者の許しの後。
- `/tmp` は再起動で消える。続きに要る台本と前後の記録は私有の置き場に置く。

**How to apply:** 重い作業の前に `df -h /mnt/c` を見る。一時の worktree は、終わった日に作った担当が `git worktree remove` で消す(案として利用者に示した・枝は残す)。Docker が落ちたら、まず C の空きを見る。
