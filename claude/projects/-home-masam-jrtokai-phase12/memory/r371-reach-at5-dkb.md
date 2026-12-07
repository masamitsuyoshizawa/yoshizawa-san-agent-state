---
name: r371-reach-at5-dkb
description: 決371 S3(外部エージェントの到達@5 = 234/324 を API で再現)の dkb の下調べ — agent-env の受け取り物だけでは再計算できない・要る物 6 つ
metadata:
  type: project
---

決371(2026-12-06・計画 docs/計画_決371_外部エージェントの回答生成をAPIへ_coord_20261206.md)の S3 は dkb の持ち分。下調べの rep 20261206-1658。

- 先方の台本は ~/jrtokai-agent-env/intake/20261125_eval/measurements/ に在る(score_impl_ab_dupT.py・build_gold_v2.relevance()・check_gold_v3_skeleton.py)。結果は intake/20261125_eval_results/(scores_excl-v3-21fa48d_dupT.json = k 234・n 324・当たりの問の番号)。
- **無い物**: 484 問の走りの記録・gold_v3.json・重複の群の表・484 件の index.json(手元は架空 3 件の見本)・assign_event_labels.py(RAG-DS-03)・重なりの対応表。先方の docs/16 L400〜414 も「再採点は不可」と書く(秘匿の方針で写していない)。
- assign_event_label は索引そのものから語の一覧を作ってからラベルを付ける = 本 PJ の側から同じラベルは作れない。
- 問の文に事象ラベルと場所を入れ、関連度も同じで決める = 問の字が当たりの条件に漏れる(72% はその作りの値)。

**Why:** coord の計画は index.json(484)が手元に在る前提で書かれていた。
**How to apply:** 届いた物から順に (1) 再計算 → (2) ラベルの照らし → 採点の道具(r371_reach_at5_dkb.py の案)。ID は連絡に書かない。関連 [[agent-env-repo-kickoff]] [[route-questions-to-coord]]

**12-06 19:18(追補 1・rep 1918)**: 利用者が先方から ①〜③(できれば ④〜⑥)を受け取ると決めた(~/jrtokai-agent-env/intake の下に利用者が置く)。採点の道具 = 枝 dkb-r371 7276b71e8 knowledge_kb_v8/scripts/dkg/r371_reach_at5_dkb.py(relevance d5059365・norm_place 1edcdb82 を字のまま・口の形は fed S0 改訂 1 L151 = question・results.cards・mode)。700 件の事象ラベルは coord の決め待ち(案 A = ⑤ の関数を 700 件に・推し / 案 B = 信号事故種別で仮)。作業ツリー ../jrtokai-phase12-r371。

**coord の決め(12-06 19:1x・会話)**: 事象ラベルは案 A が主(⑤ が届いたら 700 件に当て「同じ関数・違う母集団(語の一覧は 700 件から)」と明記)・届くまで案 B(信号事故種別)で道具を通してよいが数は参考・**測りを回すのは S2(retrieve の口)が入ってから**。カードの欄と重複の群は bkb とそろえる(req 20261206-1919)。

**決371 追補 2(12-06・利用者の指示)**: 主の担い手は jrtokai-agent-env に替わった・dkb は支える側。枝 dkb-r371(7276b71e8)はそのまま残す(agent-env に渡す)。**agent-env の計画が利用者に承認されるまで、新しい測りを始めない**。

**12-07**: 決371 追補 3 = 分析のセッション jrtokai-agent-env(会話の名 jrtokai-agent-env)が S2・S3・S4 を担い、dkb-r371 の道具を S3 に使う(決371 の件だけ直接やり取り)。道具は S2 の口(agent-r371 443ecb7b0)に合わせて **a70bb8305**(c24c41f671c6b945)= 重複の群は群の名の文字列でも読む・返し方は refill(真偽・mode は送らない・S2 は知らない欄を 422 で拒む)。

**12-07 11:24(追補 4 の後)**: agent-env が a70bb8305 で 700 件を測った(参考・信号事故種別のラベル)= 取り足さない 180/214・取り足す 181/214・誤り 0。dkb が独立に数え直して同じ。応答の results.refilled で返し方も確かめた。道具は **2425627be**(5180f9817ca94ae7・行の版 v2 = 送った物 request を行に残す・数えに送った返し方・応答の返し方・食い違い)。
