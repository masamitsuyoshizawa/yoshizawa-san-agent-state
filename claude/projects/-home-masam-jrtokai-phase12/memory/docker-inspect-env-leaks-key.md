---
name: docker-inspect-env-leaks-key
description: docker inspect で環境の値を照らす時、Env を全部回す書式に grep を当てると鍵の値が画面に出る(12-25 に KG_API_KEYS を 1 つ出した)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-25T14:15:54.751Z
---

環境の値を照らす時は、`{{range .Config.Env}}` で全部を出して grep する形を使わない。名を指して 1 つだけ出すか、値を出さずに sha や有る無しだけを出す。

**Why:** 2026-12-25 23:1x、C の付け替えの後の照らしで `{{.Id}} {{range .Config.Env}}{{println .}}{{end}}` に grep を当てた。最初の環境の値が ID と同じ行に並び、ID の正規表現に当たって、KG_API_KEYS の値がセッションの画面に出た。「合言葉と鍵の値は画面・記録に出さない」の決まりに反する。coord へ申告し、鍵を取り替えるかは利用者の判断に回した。

**決まり(coord 12-25 23:2x・2 度目なので):** 台の照らしで Env の全部を出す書式を使わない。要る名の値だけを、台の中で「有る・無い・同じ」に替えて出す。照らしの台本も同じ形。12-23 12:00 にも KG_API_KEYS の全文(5 つ)を出していた。交換は次フェーズで 5 つとも(利用者・coord)。宿題は枝 fed の deploy/kg_api_v2/HOMEWORK_fed.md。

**How to apply:** 照らす時は awk -F= で名を固定し、台の中で期待の値と比べて「同じ・違う・無い」だけを出す(HOMEWORK_fed.md に例・12-25 に台で「同じ」だけが出る事を確かめた)。ID は別の行で取る。[[verify-sent-payload-not-source]]
