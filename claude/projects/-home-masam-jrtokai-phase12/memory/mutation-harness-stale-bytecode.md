---
name: mutation-harness-stale-bytecode
description: 変異を続けて回す台本は、キャッシュを書かない起動(python -B・PYTHONDONTWRITEBYTECODE=1)にする
metadata:
  node_type: memory
  type: feedback
  originSessionId: c42f9a59-4a26-4d96-9af0-ad3a7261eb7b
  modified: 2026-12-01T01:15:28.959Z
---

変異の台本で、同じファイルを書き換えては試験を回す事を続ける時は、試験を `python -B` で起こし、環境に `PYTHONDONTWRITEBYTECODE=1` を置き、始める前に `__pycache__` を消す。

**Why:** 2026-12-01 の tkb の eval_pairs の変異で、m15 だけが前の変異 m14 の落ち方(T1b)をそのまま出し、狙いの Q7 は通った。単独で回すと狙いで落ちた。前の変異で書かれた古いバイトコードが、同じ秒の中の書き換えで照らしを抜けて読まれたと見ている(推定)。逆向きに働けば、前の変異の落ち方を引きずった見かけの合格も起き得る。

**How to apply:** 新しい変異の台本は最初から `-B` で書く。前に `-B` 無しで回した変異の合格は、`-B` で回し直してから報告に使う(12-01 は読みの関数 24 と D の ID・読み手の部品 10 を回し直し、全部が狙いで落ちた)。関連: [[re-check-must-stop-the-write]]。

再発(2026-12-03・rkb): scratchpad の変異の台本 mut_i2/mut_ri/mut_i3 が `python -m pytest` を -B 無しで回していた。最後の変異が元と同じ長さで、戻した後の試験が古い .pyc を読み 1 件落ちた(コミットは正しかった)。台本を写して作る時も、起動に -B と PYTHONDONTWRITEBYTECODE=1 を入れてから回す。
