---
name: re-check-must-stop-the-write
description: "re: の実在の照らしは、書く台本の中で assert にする(画面に「無い」と出ても投函が進んだ)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c42f9a59-4a26-4d96-9af0-ad3a7261eb7b
  modified: 2026-12-01T00:22:01.426Z
---

連絡文の `re:` の実在の照らしは、書く Python の中の `assert`(本体の `docs/comms/` か、相手の枝の `git cat-file -e <枝>:<道>`)にする。シェルで照らして結果を出すだけでは、「無い」と出ても次の行の投函とコミットが進む。

**Why:** 2026-12-01 に、dkb が会話で伝えた便の名(0921)をそのまま `re:` に書いた。照らしは「does not exist」と出たのに、同じコマンドの中で書き・コミット・本体への早送り・push まで進んだ。実の名は 0920 で、dkb の訂正で気づき、数分前の自分の便だけを直した(過去の分は直さない決まりとは別)。

**How to apply:** 書く台本の頭で、`re:` に書く名を全部 `assert` で照らす。相手の連絡が会話で来た時は、名を `git ls-tree --name-only <枝> docs/comms/ | grep <日時の頭>` で先に引いてから書く。関連: [[merge-only-main-not-peer-branches]](相手の枝は取り込まず読む)。
