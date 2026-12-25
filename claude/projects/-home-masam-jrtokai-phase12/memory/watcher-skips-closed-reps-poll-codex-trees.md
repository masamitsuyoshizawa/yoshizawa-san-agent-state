---
name: watcher-skips-closed-reps-poll-codex-trees
description: ai-hub の見張りは status が closed の rep を coord に知らせない — rev・agy に頼んだら、coord が自分で両方の木を数える(12-21 に rev の答えを 2 度、4〜5 時間見落とした)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-21T11:24:22.129Z
---

2026-12-21、rev の rep 10:05(駅の守りの再点検)と 14:58(大きくして見る・第 3 回の点検)は、どちらも status: closed で書かれ、見張りの記録は「打たない(終端: status が closed)」だった。coord は「見張りが知らせる」と待ち、4〜5 時間見落とした。同じ日、agy は窓が見張りの組に無く、頼みが届いていなかった(ai-hub status の窓の一覧に agy が無い)。

**Why:** 見張りが coord に打つのは外部エージェントの成果の一部だけで、閉じた rep は終端として扱う。窓の無い相手には打てず、保留のまま残る。

**How to apply:** rev・agy・pla・uix に頼んだ後は、`ls /home/masam/jrtokai-phase12-{rev,agy}/docs/comms | grep <日付>_<略号>_to` で答えを自分で数える(利用者が「状況を」と言う前に)。頼んだ直後に `ai-hub status` の窓の一覧に相手が居るかも見る。居なければ利用者に窓を開いてもらう。関連 [[ai-msg-lab-auto-trigger]]
