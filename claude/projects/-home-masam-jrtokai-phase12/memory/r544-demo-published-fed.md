---
name: r544-demo-published-fed
description: 追補 544 のデモを V2 で公開した(2026-12-25 01:42 JST・fed)・印と戻し方・2 度打ちの注意
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T16:43:22.303Z
---

追補 544 の合成だけのデモ画面を、V2 の台で 2026-12-25 01:42 JST に公開した(利用者の 1 行 `python3 -I go_r544.py`・台本 b172a6b09)。37 口は悪くなった 0、止まりは 0 秒。

- 台: 箱 r544-agent-api-demo・内向きの網 r544-demo-net・nginx の v2.conf に印つきの段(容器の中だけ)。印は /root/r544/run.json(状態 = 置いた)。置き場は /opt/r544-demo。
- 戻し: `ssh kb-demo-ec2-v2 'sudo python3 -B /opt/r544-demo/ec2_r544.py remove'` の後に `verify_r544.py removed`。終わりの日 2027-01-31 に remove と cleanup。
- 置く前の控えは手元の私有の r370/r544/verify_baseline.json。

**Why:** nginx の容器を作り直すと段が消えて、箱と網だけが残る。また、公開の後に go_r544.py をもう一度打つと、before が外れて控えが消える(手直しは未済・12-25)。
**How to apply:** go_r544.py は手直しが済むまで 2 度打たない。nginx を作り直したら remove → before → check → place の順で戻す(計画 改訂 3 の 4 の 2)。関連 [[r538-pdf-v15-switch-fed]] [[r533-demo-webui-tkb]]

**追補 550 の 3(12-25 03:0x)**: 頻度の組は now(公開した組)と r550(全体の溜め 150・開く時 20・検索 40・頻度は 5 のまま)の 2 つだけを ec2_r544 の PROFILES に固定(455ea3a31)。値は sim_r550_burst.py で決めた(最小 141・19・36)。載せていない。追補 552・553(本番の API につなぐ作り替え)の置く台本の既定に入れて 1 回で載せる。2 度貼りの穴も直した(before が rc 3「もう公開されています」)。公開の側の案は docs/設計_デモを本番のAPIにつなぐ公開の側_案_fed_20261225.md(V2 の config.py に ACCIDENT_AUTH が無い・鍵は nginx が足す形・AutoAccr の受付 40 件が実を含むかは不明)。
