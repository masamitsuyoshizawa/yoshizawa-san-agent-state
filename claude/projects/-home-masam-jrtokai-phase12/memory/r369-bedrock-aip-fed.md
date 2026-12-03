---
name: r369-bedrock-aip-fed
description: 決369(2026-11-30 利用者承認)= 今のアカウントの Bedrock をモデルごとの AIP(タグ CmBillingGroup=sat-jrtokai)に。fed は kg_api の llm_providers に対応表を最後の層で(fed-r369aip)
metadata:
  type: project
---

決369 = 会社の AWS の管理の方針で、Bedrock をモデルごとのアプリケーション推論プロファイル(AIP)で呼ぶ。コードは名を残し、送る直前に「モデルの ID → AIP の ARN」で置き換える。ARN は coord が作る。v1 の例外は利用者が承認済み(v2 で先に確かめる)。

- 2026-11-30 17:38 rep 1738・設計 `docs/設計_決369_BedrockのAIPの対応表_fed_20261130.md`(0d73d8af4c983126)・実装 枝 fed-r369aip 808c2463f(llm_providers.py a46a71108ca271d2・explore_judge.py 19e5656a71c6234e・rev 待ち)。KG_BEDROCK_AIP_MAP(JSON)・KG_BEDROCK_AIP_REQUIRED=1 で対応表に無いモデルは止める・**置き換えは最後の層 AipClient(素の boto3 を包み converse の modelId だけ)**・名・記録・使用量は名のまま・地域の違いは止める・誤りの文に ARN を書かない・今の行 0 行変えず(クラスの後で _get_client を包む)・試験 31・変異 5。
- **bkb の条件(coord 経由・bkb rep 1734)**: accident_kb_v7/scripts/llm_usage.py の MeteredClient は送る時の modelId で単価の行を引く = 置き換えが手前だと全部 COST_PRICE_MISSING。llm_usage は _get_client を差し替えるので kg_api の包みは働かない → bkb が素 → AipClient → MeteredClient の順に包む・根の写しに同じ部品。
- 残り: ckb = kb_demo_v6/llm_providers.py(fed_eval の判定が読む)・MCP の担当 = UNI と UNI2(直の boto3)・v2 は REQUIRED=1 推し(呼び手の項目を数えて AIP をそろえる)。test_llm_providers_additive.py は main でも A3・A5 が落ちる(決118 の基準が古い)。

**Why:** 会社の請求の振り分け(タグ)。AIP を通らない呼び出しを作らない。
**How to apply:** 共有の llm_providers.py は加法だけ(今の行を変えない)・LOCKS 済み(rev の後に解放)。関連 [[ec2-bedrock-fallback]] [[r368-v1v2-parallel-fed]]
- 追補 4(ckb rep 1742): kb_demo_v6 は正本を実行する層 = 私の枝が入れば評価の判定にも効く。留意 2 つを efdede520 で直した = fed_eval の CountTokens は AIP の設定が在る時は呼ばずバイト数の上界(印 utf8_bytes:aip_no_count_tokens)・読み込んだ llm_providers の道と sha16 を台帳の行に(_PROVIDERS)。fed_eval の試験は PYTHONHASHSEED=0 で回す(無いと rc 1 で起動し直しの文だけ)。bkb の llm_usage の直し fcf8a8b57 は私の枝と同時か後。
- 18:15 **rev 1750・1753 = 要是正 → ef03f3a96 で直した(rep 1815)**: fed_eval は AIP の照らしを数える・確保する前(_aip_precheck・正本のモジュールから bedrock_call_target)= 外れは台帳 0・止める条件は how.startswith("utf8_bytes")・台帳の行に exec_path・exec_sha16(送る処理を定義した正本)・ARN は fullmatch と re.ASCII(re.ASCII は同じ振る舞いの変異 = [a-z0-9-] は旗なしでも全角を通さない)・AipClient が SDK の誤りの文から ARN と 12 桁を伏せる(Error.Code は残し ClientError を作り直す)・誤りの文の名は _safe_model_name・measure_d_a も包む。llm_providers 5dd3a18dd9d9d291(98 行足し 0 行消し)・fed_eval a2b8e0b4cb63532b。aip 39・fed_eval 判定に 6 件・変異 6 のうち 5。bkb へ根の写しに同じ字の定義(info 1815)。M2 の haiku-5-5 の AIP は 12 に無い。**教訓: 変異の数えは FAIL の行でなく rc で(落ちて途中で止まると FAIL 0 に見える)**。
- 19:05 rev 1833 = 要是正(正本と根の写しは 10 か所一致 = bkb 815112630 合格)→ b505ca472(rep 1905): 正本の Bedrock の invoke に usage_counts_present(SDK の応答に入力と出力のトークン数が整数で在ったか・加法 3 行)・fed_eval の _valid_usage はそれが偽なら無効 = usage_missing で停止・旧い実装(bedrock_call_target が無い)+ AIP の設定 = 数える・確保する前に SystemExit。llm_providers b40e7d8e8e4e15d6(101 行足し 0 行消し)・fed_eval 8f8aa613ee05b58c。試験 6(本物の provider に SDK の応答を合成)・変異 3。**test_fed_eval_judge_path.py は FAIL が在っても rc 0(FAIL の行で数える)**。bkb は usage_counts_present の 3 行を根に写す。
- 19:42 rev 1916 = 要是正(欠けと 0 の区別・旧い実装の止めは解消)→ 477214f26(rep 1942): Ledger.settle(halt_reason=…) で精算と停止を 1 回の保存に(usage_missing・call_failed・上界の破れ)・reserve で「utf8_bytes の上界で usage_missing か call_failed の行が在るのに止めが無い」台帳を止めにする(halt_ack の行は除く)。fed_eval 15e0a47aed930732。試験 3・変異 2。本体へは fed-r369aip の全部を 1 度に(正本と fed_eval の組が要る)。
- 20:55 rev 2043 = 前の指摘は解消・条件付き(旧い台帳で上界の破れの精算の後に中断した行)→ 読むだけの数え: JSON 69,138・台帳の形 14(data/eval/fed の 9/26〜10/15)・**上界の破れの行の在る止めの無い台帳 0**・照らせない行の在る止めの無い旧い台帳 2(b_order_20260926・opus55_20260927)。d5ec1b517 で _broke_bound を足し reserve で自動で止める(fed_eval a03dd50d0707fafa)。設計 改訂 1(80f54c0e06998644)§5-2 = 旧い台帳は新しい版で使わない・組で配る・exec_sha16 を照らす。rep 2055。次 = coord が fed-r369aip の全部の取り込みを利用者に諮る。
- 決369 追補 11: 利用者の承認で fed-r369aip d5ec1b517 の 6 ファイルを bkb の使用量の部品・根の写しと一緒に本体へ(be51a3813・GitHub 済み)。6 ファイルとも枝と同じ sha を確かめ、LOCKS を解放した。coord の注: fed_eval は既定で fed の作業の木を読む(FED_EVAL_BASE の既定)= ほかの木で回す時は向け直し。次 = v2 で対応表を設定し答えが変わらない事の確かめ(coord が段取り)。
- 決369 追補 16(11-30 21:54): v1 の kg_api・MCP・Dify は AIP に切り替え済み。**手元で Bedrock を呼ぶ台本は、回す前に `source /home/masam/jrtokai-phase12/knowledge_kb_v8/data/private/r369/aip_env_tokyo_20261130.sh` を当てる**(東京の 12 種・値は写さない)。対応表に無いモデルは先に coord へ。
- 2026-12-01 見つけた追随漏れ(私の見落とし): 決369 で accident_kb_v7/scripts/llm_usage.py に札(AIP_TARGET_INVALID・AIP_UNSUPPORTED)を足したのに、intake_contract.py の PIPELINE_REASON_CODES の生成区画を `gen_intake_pipeline_codes.py --write` で書き直さず、本体の test_intake_contract C9 が落ちたまま 2 日。直し = fed-ic9 f69efd0d9(coord に取り込みの可否を req 2018)。**工程のソース 4 本(ingest_pipeline・ingest_bundle・llm_usage・ingest_one)を変えたら、同じ便で --check を回す**。
