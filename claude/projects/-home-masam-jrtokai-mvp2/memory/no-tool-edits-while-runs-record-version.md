---
name: no-tool-edits-while-runs-record-version
description: 背景の送り(p1_send など)が回っている間は scripts/drawing を書き換えない・回ごとの記録が道具の sha と未コミットの有無をその時点のファイルから書く(2026-11-05・dgr)
metadata:
  node_type: memory
  type: feedback
  originSessionId: f2466b81-8151-4096-bceb-5b31bb9bd85d
  modified: 2026-11-05T06:08:05.442Z
---

背景で回っている送りの道具(`p1_send.py` など)は、回ごとに `common.tool_version(__file__)` で、その時点のディスクのファイルの sha16 と `git_dirty` を記録する。読み込み済みの古いコードで回っていても、記録は新しいファイルを指す。新しいファイルを置いただけでも `git_dirty: true` が残る。

**Why:** f12fc の 3 種の送りの最中に p1_views.py を置き、数秒〜数分の間の回に未コミットの印が残りうる形になった。数の差の決まりも、p1_send に入れると古いコードで回った回の記録が新しい sha を指すので、使う側(p1_output)に入れた。

**How to apply:**
- 送りの最中の新しい道具や直しは、scratchpad の写しで書いて試す(`sys.path` に写しの場所を先に足し、写しのモジュールを先に import する。ほかの道具が自分の場所を `sys.path` の前に足すため)。
- 置いたらすぐコミットする。
- 送りの道具そのものの直しは、送りが終わってから次の図の前に入れる。
- 関連: [[commit-tool-before-writing-handoff]]・[[leak-check-before-tool-commit]]

2026-11-22 追記(coord): 確かめの画面でも同じ事が起きた。共通の部品(rui.serve・rui.App)は、問いを開くたびに、作り手の木の ui.js・ui.css を読み直す作りだった。dgr が次の回の足し(0.9.11)を木の上で作っている間、配っていた 8753 と 8756 の画面に、未コミットの版がそのまま入っていた(coord が、画面の中の字と、main の版・dgr の木の版を照らして確かめた)。答えは 0 で、害は出なかった。dgr が戻し、部品を「起動の時に読み込んで持つ・起動の時の字の sha16 を記録と知らせに書く」形に直す。acc_review_server.py は、回の置き場の index.html を配るだけなので当たらない。
**coord の確かめに足す事:** 画面を利用者に案内する前に、配っている画面の中の ui.js・ui.css が、coord が数えと試しで確かめた版(main の版)と同じかを照らす(版の番号だけを見ない)。作り手の木に、部品の未コミットの変更が無い事も見る。

追記(2026-12-11・kgb): 決370 の A4 の測り(run_agent の回・回ごとに作業ツリーの kb_api.py で API を立てる)を裏で回している間に、A2 の作りで kb_api.py を直してコミットした。使われない引数と版の字だけで答えは変わらないが、回の版の字と api_impl が途中で変わり、coord に「測りの途中は道具を直さない・写しで試して測りの後に入れる」と言われた。裏で回す測りを始めたら、終わるまで指紋に入るファイル(kb_api・check_input・ingest・run_agent・mcp_kb など)に触れない。触れてよいのは画面(kb_demo_v2)と設計書だけ。
