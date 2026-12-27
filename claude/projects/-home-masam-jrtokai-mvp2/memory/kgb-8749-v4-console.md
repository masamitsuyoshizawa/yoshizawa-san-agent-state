---
name: kgb-8749-v4-console
description: デモ v4.0(3 列の画面)の手元 8749 の立て直し方と、作って分かった落とし穴(2026-12-24・決467・決468)
metadata:
  type: project
---

手元 8749 = `scripts/demo/kb_console.py`(v3.9 の口を使い、画面だけ別)。起動の命令と環境は `data/private/kgb/tools/demo8749/{cmd8749,env8749}`・KB_STAFF_USERS=staff を足す・裏の作業として立てる。画面のファイルは立ち上げの時だけ読むので、直したら立て直す。

**Why:** 手元はサブスクリプションの経路(claude -p)だけ(決468)。KB_AGENT や KB_BEDROCK_* が在ると立たない。記録の置き場は名の終わりが `_v4`。続けて聞くは手元ではできない(前の会話を渡す口が無い)。

**How to apply:** 試験は `kb_console.py selftest`(架空のデータ・写しは KB_CONSOLE_SHOTS)。数の試験が全部通っても、写しを目で見る(引用符の中の `${…}` がそのまま釦に出ていた)。CSP のため、Playwright の wait_for_function は式の字でなく関数(`()=>…`)で書く。東京の開発の確かめで「AI に聞く」は押さない。関連: [[kgb-8747-restart-procedure]]・[[demo-changelog-append-every-change]]

**機械の再起動の後(2026-12-25)**: 店の容器(neo4j-mvp2-kg-r2-a・c・v・d・t と r23-b)は自動で立たない。`docker start` してから 8747・8749 を立てる。検索の速さの測りは `scripts/demo/bench_search.py`(問いの字と前の控えは data/private/kgb/bench475/)。検索を覚えて使い回す部品は v4.0 だけ(`search_speed.py`・決475)で、KB_SEARCH_SPEED=off で前の動きに戻る。

起こす順の全部は `data/private/kgb/tools/起こす順_手元のデモ.md`(店 6 つ → 口の確かめ → 画面)。12-25 に、機械のメモリ不足で Claude Code が 8747・8749 を止めた事が在る(空きを見てから立てる)。
