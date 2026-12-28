---
name: r655-agent-package-tkb
description: 追補 655 の tkb の分 = 登録管理のデモの画面と、エージェントの開発者に渡す一式。第 4 版は 12-28 に点検合格・coord が利用者に渡す
metadata:
  type: project
---

追補 655(利用者 2026-12-28 の急ぎ): 登録管理の画面は同僚の開発者がエージェントに作る。tkb は、渡す一式(文書・作り物の API・見本・試験)とデモの画面を受け持つ。

- 正本 `docs/V2_登録管理_エージェント一式_20261228/`。**第 4 版 = コミット f5d4ff2fc**(仕様は rkb ecc00dcbf)・ZIP `~/.local/share/r655_agent_package_v4/`(sha16 fc8be8d4f12aaba4 = 第 4 版)。機械の登録はエージェントで作らない(顧客の側が使う)・鍵は manage だけ・中継 2 台の控えを毎回読む。**4 回目の点検は 2 人とも合格(12-28)・coord が利用者に渡す。** 次の版に入れる後でよい点(便 1454_uix・1456_rev の package-review-4): 2.2 に別の台の送信中は再送せず照会する例・同時発行は台をまたいで防げない事・2 章の見本の権限は submit と review・ログアウト時の保持は番号固定時・送信中に別の台から照会する試験。 第 3 版 6dba824dc は古い。
- 中継の直しは一式だけの差分 `sample.patch`。デモの公開の後にデモへ入れ、差分を消す。
- **デモの差し替え**(許しは追補 658・公開は点検の合格の後): **プログラム 8f632e6df**(47ed94a16 は使わない)・fed の台本 7bed251ba との組で差し替えと戻しは 6 回合格・台本 の `deploy/r655/demo/`(check_box・words・compare_public・through_public)。像は替えない。差し替えと戻しの台本は fed。検索・一覧・図面は公開中の版と同じと確かめた(作り物の V2)。
- 同じ合言葉の人は同じ番号 user-01 になり、元のファイル名も互いに見える(coord に判断を頼んだ)。
- 組み方: `/home/masam/jrtokai-phase12/venv/bin/python -B make_package.py <出す先> --spec <rkb の版>`(HEAD のコミット済みの物だけを読む)。
- rkb の試しの受け口 0b4a6ca85 と画面の通しは、4 つの道・確認・確定・PDF・Excel の紙面・期限まで通った。

**Why:** 本番への切り替えは API の側だけで行い、エージェントのコードは替えない、が利用者の求め。
**How to apply:** 一式を社外・同僚へ送る事、V2 に載せる事、実の AI を呼ぶ事は、それぞれ別の許し。公開中の版 f794ce084 は替えない。関連 [[r655-trial-registration-rkb]]・[[r533-demo-webui-tkb]]。

**デモを次に替える時の宿題(rkb 12-28 21:07)**: relay.py の by_tool は MCP の HTTP 413 を upstream_auth(鍵の不備)にする → `size` の文に。替える前に coord へ。公開中の MCP は約 3 MB を越えると断る(rkb f1eebebc6 で直す・点検はまだ)= MCP を見せる時は 3 MB より小さいファイルで。
