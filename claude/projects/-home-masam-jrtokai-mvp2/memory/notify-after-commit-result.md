---
name: notify-after-commit-result
description: コミットの知らせは、コミットの結果(漏れの検査の合格とハッシュ)を見てから送る・同じ呼び出しの束で送らない(2026-12-03・dgr・rep 1611)・`git log -1` のハッシュは前のコミットでも出る(2026-12-18・kgb・v3.0 を 5133f5f4 と誤って知らせた)
metadata:
  node_type: memory
  type: feedback
  originSessionId: f2466b81-8151-4096-bceb-5b31bb9bd85d
  modified: 2026-12-03T07:12:36.637Z
---

coord への「コミットしました」の知らせ(SendMessage)は、コミットの呼び出しの結果を見て、漏れの検査が通りハッシュが出た事を確かめてから送る。コミットと知らせを同じ呼び出しの束(並べた道具の呼び出し)で送らない。

**Why:** 2026-12-03、rep 20261203-1611 のコミットと知らせを並べて送った。漏れの検査がありふれた文末(〜していなかったため)に当たってコミットが止まり、コミットされていない rep を知らせた。後で直してコミットし、訂正を送った。

**How to apply:** コミットの呼び出しを単独で回し、出力のハッシュを知らせに書く。漏れの検査に当たったら、言い回しを直してからコミットし、その後に知らせる。関係: [[pipefail-before-chaining-checks]]・[[leak-check-banner-false-positive]]

**再発(2026-12-18・kgb):** `… && git commit -q …; git log --format=%h -1` の形で、commit が通らなかったのに `git log` が前のコミット(LOCKS の予約)のハッシュを出し、それを v3.0 のコードのコミットとして coord と rev の req に書いた。coord が未コミットの 6 ファイルに気づいた。**How to apply の足し:** コミットの後は `git status --short` で未コミットが 0 か、`git log -1 --format=%s` の題が今のコミットの題かも見る。commit は `-q` を付けずに出力の `[ブランチ ハッシュ]` の行を見る。
