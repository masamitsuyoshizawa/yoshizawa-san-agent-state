---
name: r368-v1-v2-parallel
description: 決368(2026-11-30)= 今の EC2 を v1(1.0・データ含めて凍結)、追加開発を入れた API と DB を v2(2.0)として、今のアカウントの新しい EC2 で並行に提供・回答の品質と名伏せを比べる
metadata:
  type: project
---

2026-11-30 利用者: 新アカウント(3833)の LLM の利用の承認が滞っているので、今のアカウント(4458・今の EC2 の在る所)で v2 を作る。決め = v2 は同じアカウントに新しい EC2・入口は今の CloudFront に `/v2` の道・MCP-UNI2 は 1 つのまま、呼び先を v2 の段 1 の受入(v1 と差 0)の後、機能が入った段で v2 へ・新アカウントの複製は 2 台とも消す(11-30 に消した・残り 0)・今のアカウントへの書き込み(新しい EC2・CloudFront の道・UNI2 の呼び先)はこの承認で許す・**v1 の EC2 の中身には触れない**。記録 = `docs/comms/20261130-1255_coord_to_all_dec_r368-v1-v2-parallel-api-in-current-account.md`。

**Why:** 回答の品質と名伏せの状況を v1 と v2 で比べたい(利用者)。今の EC2 は空きが無い(メモリ 15 GB 中 11 GB・ディスク 92%)ので相乗りはしない。

**How to apply:** 決365 の「試験の環境」・決367 の 1 件ずつの投入の I2(実測)は、この v2 の EC2 に当て直す。比べの道具は同じ問いの束を v1 と v2 に投げて並べる。今のアカウントの役割 JrTestEnvBedrockBorrow は残した(消すかは後で諮る)。関連 [[test-env-r365-plan]]・[[customer-spec-r367]]・[[aws-account-migration-20261031]]。
