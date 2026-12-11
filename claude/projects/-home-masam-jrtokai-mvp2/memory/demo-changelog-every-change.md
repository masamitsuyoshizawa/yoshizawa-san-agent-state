---
name: demo-changelog-every-change
description: デモを変えたら毎回、画面の「変更履歴」の元 scripts/demo/CHANGELOG.json に足す(利用者の決まり・2026-12-12)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 85f25ae1-06b2-4f77-8b2b-5e740c5782d5
  modified: 2026-12-11T16:17:23.674Z
---

デモ(kb_demo_v2.py の画面・API の答えの出方)を変えた時は、毎回 `scripts/demo/CHANGELOG.json` のいちばん上の版に、利用者の言葉で 1 行足す(新しい版を出す時は版の項を足す)。

**Why:** 利用者の指示(coord 経由・2026-12-12)。画面の折り畳みの「変更履歴」がこのファイルを読む。v1.0(12-02 公開)・v2.0(12-11〜12)から始めた。

**How to apply:** 決めの番号・セッション名・sha などの社内の言葉は書かない。漏れの検査(8 字)に自分の画面の言い回しが当たりやすいので、言い換えて書く。code だけの束を作る前に足す。[[kb-demo-prototype-state]]
