# 計画(案): 外部エージェント(指令長AI)の回答生成を API に移し、類似の検出率 72% を API で再現する(2026-12-06)

## 1. Context(なぜ)

- 利用者の依頼(12-06): 外部エージェント(`~/jrtokai-agent-env` で分析してきた指令長AI)の機能を API 側へ移す。フィードバックは不要。回答を生成して出力する部分を詳しく解析し、要る DB は API の中に持つ。エージェント側で測った「類似情報の検出率 72%(到達@5 = 234/324)」を API で再現する。**既存の v1・v2 の口はそのまま**、追加の口で実現する。
- 利用者の決め(12-06 AskUserQuestion): (1) 3 つの機能とも移す(指令対応・摘録横断・図表QA)(2) 72% は同じ測り方で両方(先方と重なる 331 件 + 本 PJ の件)(3) 先方のコードとプロンプトは写してよい(利用の権利は確認済み)。

## 2. 調べで分かった事(確定)

| 点 | 中身 |
|---|---|
| 今の API | `kg_api/app.py` に routers を `include_router` で足す作り。旗で入切する前例 = tacit・intake(app.py L104・L113)。**旗を切れば凍結した 38 の口と openapi は不変**。外の `/v2/...` は nginx が `/v1/...` に渡す(kg_api の中に /v2 の接頭は無い) |
| 似た事故の検索 | `POST /v1/accident/similar`(`kg_api/sources/accident_similar.py`)= bge-m3 + BM25 の RRF・`exclude_ids` を重複の群に広げる・LLM なし。索引 `kg_api/kb/index_similar`(bkb-sim-2)は `knowledge_kb_v8/scripts/bkb/accident_similar.py` が B の Document.text から作る |
| LLM | `kg_api/kb/scripts/llm_providers.py`(AIP の対応表 KG_BEDROCK_AIP_MAP・決369) |
| 外部エージェントの回答生成 | 3 機能とも「規則の分解 → 計画表で道具を選ぶ(LLM なし)→ 道具を並べて実行 → 生成の LLM 1 回 → 機械の照らし」。指令対応 = Sonnet 5・最大 2 回、摘録横断 = Sonnet 5 1 回、図表QA = Haiku 4.5 1 回。呼ぶ KG の口 = `/v1/{graph}/ask`・`cypher`・`/v1/docs/search`・`/v1/federate/retrieve`・`/v1/dkg/diagnose`・`/v1/{accident}/doc/{id}` |
| 外部エージェントの DB | (a) 検索層 SAT(Azure AI Search)の事故の原本の索引(ページで切る・RRF)→ **API の中に置き換えが要る** (b) 手元の索引 `incidents/index.json` + 484 件の JSON(事例ID・発生日・発生箇所・信号事故種別・表題・線区・原因タグ・原因未特定)→ **API の中に同じ項目のカードの置き場が要る** (c) 対応フロー 68 本・基本フロー 17 本・原因の層の表など = 受け取り物に無い |
| 72% の測り方 | 問い = `発生箇所 + "で" + 事象ラベル + "が発生している。似た事例はあるか"`(484 問)・自分と同じ本文の重複群(13 群 29 件)を除く・上位 5 枚のカードに関連度 2 以上が在れば当たり(3 = 同じラベルかつ同じ場所、または同じ原因タグ / 2 = 同じラベル(その他・故障を除く))・分母 = 除いた後に関連度 2 以上の相手が索引に在る問い(324)。**事象ラベルを付ける `assign_event_label` のコードと、正解の骨組みを作る台本は受け取り物に無い** |
| フィードバック | 評価の口・比べの頁・好みの記録・知識の木の台帳 = 移さない(学習の輪は元から無い) |

## 3. 作り(案)

### 3-1. 新しい口(追加だけ・旗 `KG_AGENT_API_ENABLED`・既定は切)

| 口 | 中身 | LLM |
|---|---|---|
| `POST /v1/agent/incident/retrieve` | 問いの文 → 似た事例のカードを順位つきで返す(`exclude_ids`・重複の群の除外・除いた分を取り足して k 件そろえる) | なし |
| `POST /v1/agent/incident/ask` | 摘録横断(検索 + KG の `ask` 相当 + 出典の照らし → 生成 1 回) | Sonnet 5 |
| `POST /v1/agent/dispatch` | 指令対応の 1 手番(`thread_id` で手番をまたぐ状態・対応フローは受け取れるまで「なし」で動く) | Sonnet 5(最大 2 回) |
| `POST /v1/agent/diagram/ask` | 図表QA(C の cypher・連動表・記号・docs・federate/retrieve 相当 → 生成 1 回) | Haiku 4.5 |

- 置き場: `kg_api/sources/agent_router.py`(口)・`kg_api/sources/agent/`(先方のコードを写した部品・頭に出どころ = 先方のコミット b69b3a4 と写した日を書く)。`app.py` に tacit・intake と同じ try/except と旗で足す。
- 先方が HTTP で呼んでいた KG の口は、API の中では**関数で直に呼ぶ**(`federation.SourceA/B/C`・`dkg_backend.diagnose`・`accident_similar.search_full`)。返す形は先方の出力の形(行・根拠・候補カード・道具の記録)を写し、封筒は `sources/common.envelope()` に入れる。

### 3-2. API の中に持つ DB(git の外・読みだけで載せる)

1. **事例のカードの置き場**(index.json の置き換え): 事例ID・発生日・発生箇所・事象分類・表題・線区・原因タグ・原因未特定・重複の群を、B から決定論で作る(後に一括追加の 6,139 件も同じ道具で足す)。伏せた本文だけを使う。
2. **事故の検索の索引**(SAT の事故の索引の置き換え): 今の `index_similar`(bkb-sim-2)を土台に、文書単位の当たりを返す形を足す。新しい索引の版の名を付け、今の `/v1/accident/similar` の索引には触れない。
3. 手引の索引(SAT の手引の索引)は、今の A(`/v1/docs/search`)で置き換える。
- 置き場は `KG_AGENT_DATA_DIR`(`index_similar` と同じく読みだけで載せる)。作る道具は bkb の台本(`knowledge_kb_v8/scripts/bkb/`)。

### 3-3. プロンプト

- 先方のプロンプト(docs/13 の写し)をそのまま写す。CLAUDE.md の決まり(プロンプトの変更は人の承認)に沿い、写した版の指紋を dec に記録して利用者の承認を得てから使う。

### 3-4. 72% の再現(LLM なし)

- 問い・関連度・分母・重複の群の除外は、先方の台本(`build_gold_v2.py` の `relevance()`・`score_impl_ab_dupT.py`)を写す。
- 事象ラベル: まず先方に `assign_event_label` と正解の骨組みの台本を頼む(利用者経由)。届かなければ、index.json に在る分類の項目から決定論で作り直し、先方の 484 件のラベルと全件で一致を照らす。
- 測るのは `/v1/agent/incident/retrieve`(先方の採点も検索の候補カードだけで当たりを決めている = LLM は要らない)。
- ① 重なる 331 件: 先方の同じ 331 件の問いごとの結果(`intake/20261125_eval_results`)と並べる。② 本 PJ の 700 件(一括追加の後は 7,000 件)。分母は「相手が在る問い」と全件の両方で示す。

## 4. 担当と段取り(各段で試験と照らし・門は rev)

| 段 | 中身 | 担当 | 門 |
|---|---|---|---|
| S0 | 仕様書(先方の流れ・道具・出力の形・プロンプトを API の作りに当てた対応表・写すファイルの一覧) | fed(agent-env を読むだけ) | rev |
| S1 | カードの置き場と検索の索引を作る道具 | bkb | rev |
| S2 | `agent_router` と `incident/retrieve`(旗つき) | fed | rev・旗を切って 38 の口が不変 |
| S3 | 72% の再現(①・②) | dkb | 結果を利用者に報告 |
| S4 | `incident/ask`・`dispatch`・`diagram/ask` とプロンプトの承認 | fed | rev・利用者の承認(プロンプト) |
| S5 | v2 の試験の環境に載せる(v1 の EC2 には触れない) | fed・coord | 利用者の承認 |

- 先方への頼み(利用者経由): 対応フロー 68 本・基本フロー 17 本・原因の層の表・`assign_event_label`・正解の骨組みの台本。
- LLM の呼び出しは S4 の試しの数回だけ(S3 は 0 回)。AIP の対応表に Sonnet 5・Haiku 4.5 が在るかを coord が先に照らす。

## 5. 守る事

- v1 の口と v2 の今の口の動きは変えない(旗が切の時、openapi と 38 の口は 1 字も変わらない)。v1 の EC2 には触れない。
- 事故の本文・場所の名・人の名は、連絡文と記録に書かない。索引とカードは git の外。
- 先方の評価の結果と比べる時も、事例 ID は連絡文に書かない(数だけ)。

## 6. 確かめ方

1. 旗が切: `docs/eval/api_validate.py` と `docs/eval/api_compare.py`(LLM なしの manifest)で、v1 の 38 の口が前と同じ。旗が入: 同じく既存の口は同じで、`/v1/agent/*` だけが増える。
2. `incident/retrieve` の試験: 除外の群が効く・k 件そろう・同じ入力で同じ順位。
3. 72% の再現: 先方の採点の台本で先方の結果を再計算して 234/324 になる事(採点の写しの照らし)→ 同じ採点で API の結果を測る。
4. 生成の 3 つの口: 合成の問いで、出力の形が先方の形と同じ・道具の記録が出る・LLM の回数が上限の内。
