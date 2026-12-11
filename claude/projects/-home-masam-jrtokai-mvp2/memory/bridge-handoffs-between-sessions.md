---
name: bridge-handoffs-between-sessions
description: 片方が「知らせを待つ」・もう片方が「出す番と思っていない」の待ち合いを coord がつなぐ・cc の rep の諮りも落とさない(2026-12-11・修正版の評価が半日止まった)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-12-11T07:14:13.939Z
---

2026-12-11: 修正版の作りが済んだ後、acc は kgb の「締めの info」を待ち、kgb は出す番と思っておらず、評価が始まらなかった。あわせて acc の rep 0818(顧客の入力例の照らしの案・needs_user_approval: yes)を coord が諮り忘れた。利用者に「状況を確認して」と言われて初めて見つけた(決398)。

**Why:** 各セッションは自分の持ち分が済むと止まる。次の段の始まりを誰が知らせるかが決まっていないと、両方が待つ。rep が多い日は、会話のメッセージで来ない rep を見落とす。

**How to apply:** ある持ち分が「済んだ」と知らせが来たら、それを待つ次の段(評価・載せ替え・取り込み)が誰の番かを確かめ、coord から両方に知らせる。区切りごとに `comms_unread.py` の needs_user_approval: yes の rep と、その日の rep の一覧を見て、諮っていない物が無いかを照らす。関連: [[relay-cc-requests-in-reps]]・[[read-every-merged-comm]]。
