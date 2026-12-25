---
name: place-name-check-before-commit
description: 便を git add した後・コミットの前に、場所の名の照らしの道具(dkb・私有 r370/place_name_check/check.py)を引数なしで回す(coord の指示 2026-12-24)
metadata:
  type: feedback
---

便(docs/comms)を git add した後、コミットの前に `python3 /home/masam/jrtokai-phase12/knowledge_kb_v8/data/private/r370/place_name_check/check.py` を引数なしで回す。rc 0 = 当たりなし・1 = 当たり在り(コミットしない)・2 = 照らせなかった。

**Why:** 実の駅・踏切・線の名が便に混じるのを防ぐため(12-24 に 827 通を照らした)。
**How to apply:** 当たったら、実の名かふつうの語かを自分で見分ける。実の名なら「(駅の名)」などに替える。都府県の名など、2 字の駅の名と同じ字のふつうの語にも当たる(12-24 の ckb の便がこの例で、そのまま)。1 字の名と、かな・英数だけの名は見ない。関連 [[pdf-pages-outside-db-not-masked]]。

**限り(2026-12-24)**: 引数なしの check.py が見るのは docs/comms の足した行だけ。docs/ や CLAUDE.md・スキルを main に入れる時は、`check.py --file <道>` を 1 本ずつ回す(「見た行 0」は、見ていない印)。
