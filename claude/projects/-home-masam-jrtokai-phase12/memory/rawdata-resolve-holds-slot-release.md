---
name: rawdata-resolve-holds-slot-release
description: accident_rawdata.resolve は成功のたびに 4 つの枠の 1 つを取る・応答を作らずに直に呼ぶ台本は毎回 finally で hold.release() しないと 5 件目で止まる
metadata:
  type: feedback
---

KG API の部品 `accident_rawdata.resolve()`(be7579b1)は、成功のたびに同時の枠(MAX_CONCURRENT = 4)を 1 つ取り、返りの辞書の `hold` で返す。枠を返すのは HTTP の応答の側。台本で直に呼ぶと、返さない限り 5 件目で止まる(2026-12-24 追補 538 の LOAD_IN で、uix と rev が実の部品で再現)。

**Why:** 偽の答えを読む試験では見つからず、30/30 でも通る形にしていた。実の部品を試験に入れて初めて分かった。
**How to apply:** 部品の関数を台本から呼ぶ時は、資源を取る作りかを先に読む。試験には実の部品を入れる(偽の答えだけにしない)。見本の数は「ちょうど N」で求める。[[synthetic-fixture-hides-rewrite-defects]]
