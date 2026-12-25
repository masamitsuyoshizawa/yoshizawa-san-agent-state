---
name: dcr-bedrock-reads-need-per-run-cap-dec449
description: dcr の Bedrock の読み(case_whole・case_extract・criteria の llm/cross・verify2)は、回ごとに利用者の承認と上限の dec を取ってから送る(決449・2026-12-20)
metadata:
  type: project
---
決449(2026-12-20 利用者の決め): 開発の AI はサブスクリプションの枠が基本。Bedrock など従量課金で読む回は、利用者が回ごとに承認し、上限を決めた dec が在る時だけ送る。

**Why:** 共通のスキル OPS-35 を mvp2 では一部だけ当てる事にした。dcr の読みの道具(case_whole・case_extract・criteria.py の llm・cross・cross_v2・verify2)は、みな Bedrock の従量課金で送る。

**How to apply:** 送る前に rep で計画と見込みの費用(道具の estimate の口で数える・[[print-only-whitelisted-fields-from-originals]] とは別)を出し、coord を通して承認と上限の dec を取る。実費は usage から足して rep に書き、超えそうなら止めて知らせる。従量課金が要らない回は、起動の前に Bedrock の設定が無い事を確かめる。
