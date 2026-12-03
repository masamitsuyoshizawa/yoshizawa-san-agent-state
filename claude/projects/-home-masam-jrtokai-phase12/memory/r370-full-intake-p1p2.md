---
name: r370-full-intake-p1p2
description: "決370(2026-12-03・利用者の優先の指示)= 事故摘録の全件追加(A0〜A6)と P1・P2 を v1 700・v2 700・v2 7,040 で比べ顧客に先に示す・群のコード T・R・L・A・P・U・V・7,000 件の LLM はサブスクリプションの claude -p"
metadata:
  node_type: memory
  type: project
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-03T05:14:38.299Z
---

決370 の計画 = docs/計画_決370_事故摘録全件追加とP1P2比較_coord_20261203.md(改訂 0)・dec 20261203-1404_coord_to_all_dec_r370-full-intake-and-p1p2-comparison.md。

群のコード(利用者が「作業グループにコードを付けて分かりやすく」と求めた):
- **T** 暗黙知(最重要・継続・tkb)/ **R** 推論 KB(最重要・継続・rkb・dkb)
- **L** サブスクリプションの LLM の通り道(L1 包み = fed・claude -p・1 件 1 呼び出し・空の作業場所・独立のプロンプト)
- **A** 追加の全件の工程 A0 新 ID・A1 伏字(漏れと過剰は容認)・A2 伏字済み PDF・A3 SAT・A4 B-KB・A5 D-KB・A6 R-KB
- **P** P0 物差し・P1 v1 700・P2 v2 700・P3 v2 7,040・P4 顧客への報告(P1 = 同種事故の上位 5 件・P2 = 原因候補・決366)
- **U** U1 1 件ずつの登録・U2 zip のまとめて登録・U3 怪しい物だけの個人情報の人手確認
- **V** v2 への載せ(決368 の段 3)

**Why:** 利用者は T・R を最重要としつつ、顧客に追加の効果(P1・P2)を先に示す必要がある。費用のため Bedrock を使わずサブスクリプションで LLM を回す(決369 の AIP はこの工程では使わない・CLAUDE.md の Bedrock 既定はこの dec が上書き)。入れ直しは容認。

**How to apply:** 報告と連絡では群のコード(A1・P2 など)を頭に付ける。計画の独立の案は pla(A・P)と agy(L・U3)に頼んだ(トークンを節約するため)。確かめ中 = Q1 A1 の人名の候補の段で原文をサブスクリプションに送るか・Q2 SAT の登録先・Q3 枠に当たったら待つ。関連 [[r366-two-metrics-bkb]] [[r368-v1-v2-parallel]] [[r367-single-entry-v2-endpoints-fed]] [[bedrock-aip-env-before-calls]]
