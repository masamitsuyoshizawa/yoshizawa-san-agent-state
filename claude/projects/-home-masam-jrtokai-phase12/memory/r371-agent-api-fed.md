---
name: r371-agent-api-fed
description: 決371(12-06)外部エージェント(指令長AI)の回答生成を API の口 /v1/agent/* に移す = 追補 2 で主の担い手は jrtokai-agent-env・fed は S0 仕様書を仕上げて渡す支える側(S2・S4 は先方の計画の承認まで待つ)
metadata:
  node_type: memory
  type: project
  originSessionId: 45cb04dc-7649-4ced-a8ee-420be939b12c
  modified: 2026-12-06T08:02:07.769Z
---

決371 = 外部エージェントの 3 機能(指令対応・摘録横断・図表QA)の回答生成を API に移し、類似の検出率 72%(234/324)を API で再現。計画 docs/計画_決371_外部エージェントの回答生成をAPIへ_coord_20261206.md。先方のコードとプロンプトは写してよい(利用者の決め)。フィードバックは移さない。

- 2026-12-06 17:01 **S0 仕様書** docs/仕様_決371_外部エージェントの回答生成をAPIへ_S0_fed_20261206.md(案 改訂 0 dfe33a4d)→ rev 待ち。先方の写し = ~/jrtokai-agent-env/intake/20261028_extagent/app_repo(develop b69b3a4a1・**読むだけ**)。
- 分かった事(確定): 3 機能とも固定実行・生成は Sonnet 5(global.anthropic.claude-sonnet-5)と Haiku 4.5(jp.anthropic.claude-haiku-4-5-20251001-v1:0)・入口から import でたどれる 74 モジュール・**先方の検索層の部品(professional_agents.rendo_fault_analysis)は受け取り物に無い** = 図表QA の lookup_table_cell・query_kg_rows・マニュアルの回答つきは置き換え・データの置き場 6 つ(flows・base_flows・diagnosis/data・incidents・decompose/data・data/pii)も無い・**部品は langgraph と google-genai を import・kg_api の像に無い**(D1)・指令対応の状態は MemorySaver(session_key は recording/user_history.py)・kg_api は 1 プロセス。
- 2026-12-06 19:15 **仕様書 改訂 1**(d75c499e)= 追補 1: **langgraph は v2 の像に足す・google-genai は足さない**(Google の API は AWS の外 = 決345 と会社の確認)→ 型だけの手元の部品 sources/agent/genai_local.py・Client は作ると止まる・LLM は Bedrock に固定・試験で sys.modules に google が 0。D2 = AIP の対応表(r369 12-01 版)に Sonnet 5 と Haiku 4.5 が在る(coord)。D3〜D5 は rev の後。
- 2026-12-06 19:27 **仕様書 改訂 2**(0c625e1a)= rev 1921 要是正 5 点: LLM は全部 Bedrock(llm_guard・ep_ask に provider を明に)・原本の名の名寄せを外し事例 ID だけで結ぶ・返す / 材料 / 記録の 3 区分(D4 = 全文を返さず保存しない)・会話は continue の印(THREAD_ID_IN_USE / THREAD_NOT_FOUND)と消去の表・旗の内で import・今の処理の関数そのものを呼ぶ契約・図表QA は answered/withheld/search_only(D5)・OpenAPI のバイトの比べ docs/eval/openapi_bytes_compare.py。**rev の往復は 3 回目が最後**(通らなければ利用者に諮る)。
- 2026-12-06 19:38 **仕様書 改訂 3**(7228c5d6)= rev 1934 要是正 5 点: **行の絞り = app.py の run_read の戻りに文脈の変数 KG_ROW_FILTER(既定は無し・新しい口が ep_ask を呼ぶ間だけ)**・外の生成の失敗は KG の答えを返さず決まった保留・目印 6 種 × 所 5・内の LLM の上限(incident/ask 3・dispatch 5・diagram/ask 7)・失効は期限の時刻に消す(掃除は次の期限まで眠る)・OpenAPI は $ref の先の型までたどる・図表QA は対象と値を先に固定して 4 つに採点。**往復 3 回目 = 最後**(通らなければ利用者に諮る)。
- 2026-12-06 **決371 追補 2(利用者の指示)= 主の担い手を jrtokai-agent-env に替える・fed は支える側**。S0 改訂 3 は rev の 3 回目を受けて仕上げ、成果を jrtokai-agent-env に渡す。**S2・S4 の実装は jrtokai-agent-env の計画が利用者に承認されるまで始めない**。MCP サーバーはその後に方針を検討。
- プロンプトの指紋(先方の試験の値・b69b3a4a1): RESPOND_PROMPT_DECOMPOSE e3843e3c・QA_COMPOSE_PROMPT 1da0d1ad・分解 914a67f5。

**Why:** 利用者の依頼(12-06)。**How to apply:** 先方の置き場には書かない・事故の本文と場所と人と組織の名は連絡と仕様に書かない・プロンプトは使う前に利用者の承認。関連 [[agent-env-repo-kickoff]] [[r370-fed-l1-u-a3]]
