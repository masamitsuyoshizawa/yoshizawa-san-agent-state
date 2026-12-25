---
name: r555-demo-switched-fed
description: 追補 555・567 で V2 のデモを 1bce843f3 の版に差し替えて公開した(fed・12-25 06:22 JST)・戻しの道・残した物・宿題
metadata:
  type: project
---

12-25 06:22 JST に、V2 のデモ(/v2/demo)を 1bce843f3 の版に差し替えて公開した(台本 枝 fed 90e834831・run.rc 0)。
- 外の止まりは 502 が 2 回で 1〜3 秒。照らしは全部合格した: verify after・41 OK→41 OK・MCP・tkb の screen_public 32/32。
- 戻しは `sudo python3 -B /opt/r555-demo/ec2_r555.py rollback`(前の箱 r544-agent-api-demo-pre-r555 と r544 の段へ)。
- 合言葉は台の /root/r555-demo/passphrase に在る。値は出さない。
- tkb の画面の台本は、手元の既定の python3 では動かない(playwright が無い)。~/.venv/bin/python で回す。

**Why:** 利用者の許し(追補 567 の 3)と coord の合図の後に、fed が台への設置から 1 行の実行まで行った。

**How to apply:**
- 前の箱・/root/r555 の控え・印は消さない。
- 公開の後の宿題が 2 つ残っている(coord の指示): 手順に中間の姿(前の箱だけ戻り設定は新しいまま)と手での直し方を足す・否定例の試しに箱の形の照らしを足す。
- 関係: [[r544-demo-published-fed]] [[pdf-v17-switched-fed]] [[r533-demo-webui-tkb]]
