---
name: tool-sha-bound-in-version-record
description: 版の記録が道具の sha256 を key に持つ道具(A1 の束ねの道具など)は、守りの数行を足しただけでも後段(A2)を全部止める
metadata:
  type: feedback
---

A1 の版の manifest の key.tool は r370_a1_merge_bkb.py の sha256 で、A2(r370_a2_dist_bkb の load_batch)は今のファイルと照らして A2_KEY_TOOL で止める。
2026-12-09 に名の表の子の版の守りとして束ねの道具に 3 行を足し(e77267b47)、全部の束の A2 を止める変更になっていた(rev も挙げず、自分で見つけて取り下げた)。

**Why:** 版の記録が指紋で結ぶ道具を替えると、その版を読む全部の段が止まる。試験は合成の版を作り直すので通ってしまう。
**How to apply:** 道具に手を入れる前に、その道具の sha256 を持つ記録と、それを照らす段を数える(`grep -rn "__file__).read_bytes" ` と manifest の key)。守りは結ばれていない側(新しい道具・status)に置く。[[count-binding-consumers-before-rewrite]] と同じ型。
