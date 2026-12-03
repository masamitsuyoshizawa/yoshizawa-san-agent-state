---
name: relay-cc-requests-in-reps
description: rep の中で cc の宛先に頼み事がある時は、coord がその宛先に直接知らせる・acc の rep 1211 の not_held の頼みを kgb が 1 日読まなかった件(2026-12-02)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-12-02T00:38:23.862Z
---

acc の rep 20261201-1211(to coord・cc kgb)に「kgb へ: not_held を使ってほしい」とあった。coord は利用者に「acc が kgb に頼み済み」と報告したが、kgb には直接の便が無く、kgb は rep を読まず、1 日手が付かなかった。同じ日に、kgb が決249 の作りも始めず止まっていたのを、coord は翌朝の現状の確かめまで気づかなかった。

**Why:** セッションは、直接のメッセージか INBOX で頼まれた物しか読まない。cc は読まれる保証にならない。承認や締めの後に「始める」と言ったセッションが、本当に始めたかを coord は見ていなかった。

**How to apply:** rep を取り込む時、cc の宛先への頼み(「〜へ:」「〜してほしい」)を探し、あれば coord がその宛先に SendMessage で直接知らせる。「始めます」と返した作業は、次の区切りで枝のコミットを見て、動いているかを確かめる。関連: [[read-every-merged-comm]]。
