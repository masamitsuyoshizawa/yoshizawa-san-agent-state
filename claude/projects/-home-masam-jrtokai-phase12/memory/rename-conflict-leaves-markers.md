---
name: rename-conflict-leaves-markers
description: 名の変わった生成物を消して作り直した枝に本体を取り込むと、git が別名どうしを結びつけ、--ours/--theirs の後も競合の印が残る事がある
metadata:
  node_type: memory
  type: feedback
  originSessionId: c42f9a59-4a26-4d96-9af0-ad3a7261eb7b
  modified: 2026-12-03T00:29:53.273Z
---

生成物(束・写しの snapshot.html)を消して別の名で作り直した枝へ、同じ生成物を持つ本体を取り込む時は、競合を解いた後・コミットの前に、`git grep -l '^<<<<<<< \|^>>>>>>> \|^<<<<<<<< \|^>>>>>>>> '` で印が残っていないかを照らす。

**Why:** 2026-12-03 に tkb-p2 へ本体を取り込んだ時、名の変わった写しどうしを git が rename として結びつけ、`git checkout --theirs` / `--ours` で解いた筈の 5 つの写しに `<<<<<<<< HEAD:…` の印が残ったまま、コミットと push まで進んだ(本体は無事・枝だけ)。

**How to apply:** 生成物の競合は、取り込み先の版(本体の版か、取り込みの前の版)を `git show <版>:<道> > <道>` で丸ごと写して解き、印の照らしを通してからコミットする。押した後に見つけたら、履歴を書き換えずに直しのコミットを足す。関連: [[re-check-must-stop-the-write]]・[[merge-only-main-not-peer-branches]]。
