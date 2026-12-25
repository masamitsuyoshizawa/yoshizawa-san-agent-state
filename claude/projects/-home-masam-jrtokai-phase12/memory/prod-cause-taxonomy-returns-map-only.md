---
name: prod-cause-taxonomy-returns-map-only
description: kg_api の dkg_backend._cause_taxonomy() は cause_taxonomy.json の map だけを返す(merge は返らない)— merge が要る時は自分で読む(12-19 に concept_votes で当て忘れ、単体の試験 U1 が 12/20 で見つけた)
metadata:
  type: feedback
---

2026-12-19、旗 concept_votes(決370 追補 404)の実装で `(_cause_taxonomy() or {}).get("merge")` と書き、merge 14 組を当てていなかった。関数の名は「表」を返すように見えるが、本体は `json.load(...).get("map", {})`。測り直しの道具と上位 5 を照らす試験 U1 が 12/20 で落ちて分かった。直しは `_cv_merge` で json を読み、空・鎖を ValueError にする。否定例(当て忘れの形)で U1・U4 が落ちる事も回した。

**Why:** 既存の関数を名と戻りの型の見当で使うと、中身の一部しか返さない物を見落とす。

**How to apply:** 既存の部品の関数を使う前に、本体の数行を読む。物差しの道具と同じ値になる事を、問ごとの並びで照らす試験を必ず置く(数の合計だけでは見つからない)。関連 [[same-name-is-not-same-implementation]]
