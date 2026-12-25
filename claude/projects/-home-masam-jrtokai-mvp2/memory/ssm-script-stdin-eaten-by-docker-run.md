---
name: ssm-script-stdin-eaten-by-docker-run
description: SSM で bash -s に手順書を流すと、途中の docker compose run や docker exec -i が残りの行を読み、終了 0 のまま途中で終わる
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-12-24T05:32:18.391Z
---

東京の載せ替えの手順書(deploy468.sh)が、`docker compose run -T … caddy validate` の所で残りの行を読み込まれ、入口の切り替えの前で「Success 0」のまま終わった(2026-12-24・coord)。

**Why:** 手順書を標準入力で渡しているので、標準入力を読む命令が続きの行を食う。終了の値では分からない。

**How to apply:** 途中の docker compose run / up / exec に `</dev/null` を付ける。手順の最後に「終わりまで流れた」と出し、その行の有無で終わりを確かめる。v4 の画面だけの入れ替えは data/private/aws_deploy/update_v4.sh。関連: [[cloud-redeploy-check-store-counts]]・[[cloud-demo-dec243-state]]
