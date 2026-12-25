---
name: acc-number-collision-stop-20261222
description: 12-22 に見つけた番号の重なり(census 700 件の最大+1 で採番 → 8,410 件の B の既存の事故を上書き・rc 0)。事故を足す投入は 1 件ずつも束も止め中・直しは bkb
metadata:
  type: project
---

ingest_pipeline の `_census_next_acc` は census(700 件のまま)だけを見て acc 番号を決める。8,410 件の B へ `--payload accident` か `a4_prepared` を commit すると、既存の acc:0701〜 を上書きし、門は止めずに rc 0 で終わる(bkb が使い捨ての台で確定・正本は無事)。止めの info = 20261222-1636・LOCKS に行あり。AutoAccr の ACCR 番号も隔離の台帳だけで 0 から振るので、本番につなぐ前にリセットが要る(追補 382・コードは未実装)。

**Why:** 正本を切り替えた時に、番号を決める材料(census)を一緒に替えなかった。
**How to apply:** 直しが main に入ったかを LOCKS で確かめるまで、事故を足す投入を許さない。正本を替える時は [[new-kind-check-all-places-kh12]] と同じく、採番・件数の元も数える。
