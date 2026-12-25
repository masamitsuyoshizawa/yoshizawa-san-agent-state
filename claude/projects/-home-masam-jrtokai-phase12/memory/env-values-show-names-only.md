---
name: env-values-show-names-only
description: 容器の環境の値を照らす時は名だけを出す・grep の当てで KG_API_KEYS の全文を出した(12-23 fed)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-23T03:06:57.478Z
---

2026-12-23 12:00、V2 の KG API の照らしで `docker inspect -f "{{.State.StartedAt}} {{range .Config.Env}}{{println .}}{{end}}" | grep -E "^20|^KG_..."` と打った。StartedAt と最初の環境の値が同じ行に並び、`^20` に当たって KG_API_KEYS(鍵 5 つ)の全文を会話の出力に出した。coord の指示: 以後、環境の値を見る時は名だけを出す。鍵の取り替えは利用者の決め待ち。

**Why:** 書式の連結で、思わぬ値が絞り込みの行に乗る。会話の出力に出た秘密は消せない。

**How to apply:** 環境は `cut -d= -f1` で名だけにするか、特定の名を python で取り出して、真偽か sha16 だけを出す。docker inspect の書式で、複数の欄を 1 行に並べない。関連 [[b8410-env-set-a-locks-out-9890]]。
