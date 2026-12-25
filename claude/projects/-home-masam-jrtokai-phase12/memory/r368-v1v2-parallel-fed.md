---
name: r368-v1v2-parallel-fed
description: 決368(2026-11-30 利用者承認)= 今の EC2 を v1(凍結・中身に触れない)・同じアカウントの新しい EC2 を v2 で並行提供。fed の段 0 の分(凍結の記録・比べの道具・/v2 の nginx・メモリ)
metadata:
  type: project
---

決368(計画 `docs/資料_決368_v1v2並行提供_構成と計画_coord_20261130.html`)= 今の EC2 kb-demo-ec2(アカウント 4458)を v1 として凍結・同じアカウントに新しい EC2 を v2・CloudFront に /v2・MCP-UNI2 は段 5 で v2 へ(CloudFront の向け替え)。段 0 凍結と見積り → 1 v2 を AMI の写しで → 2 /v2 と比べの道具 → 3 機能を 1 つずつ(名伏せ 2 回目・ACCR・6,340 件・D-KG v2・1 件ずつの投入・暗黙知・推論)→ 4 エージェント v2 → 5 MCP-UNI2。決367 の I2 は v2 の EC2 で。

- 2026-11-30 14:46 fed 段 0 = 設計 `docs/設計_決368_段0_v1凍結とv2の口と比べ_fed_20261130.md`(sha16 a26b46d166fe5faa)・rep 1446。v1 の kg_api(読むだけ・接続 1 回・LOCKS 予約と解放)= 像 jrtokai-v9-kg-api:t328-20261028(像の ID 頭 16 6f6427371bdcb221)・docker diff は pycache だけ = 動くコードは像のまま・コードと設定 237 ファイルの一覧 sha16 57c8aad1bf3269c1・口 38 = t321 の写しと同じ・設定の名 41・表は本体の git 外 knowledge_kb_v8/data/private/r368/v1_kgapi_freeze_20261130-1443.json(sha16 1512203dd83fb830)。採りの台本は scratchpad(消える)= 設計 §1-1 に命令の形。
- 比べ = api_compare.py(決365 段 1 の形)に v1 と v2 の入口・品質は同じ判定器と決366 の物差し・名伏せは現れの数だけ・208 問は LLM = 回の前に諮る。v2 の口 = v1 の 38 + 加法・外は /v2 を頭(nginx で外す・/v2/intake/ は人ごとの basic 認証と X-Auth-User の上書き・入口の切り替えは upstream の .inc の 1 行)。外の道は /v2/v1/... に決まった(決368 追補 7)。メモリ = v1 実測 kg_api 1.61 GiB・全体 11.2/15.4 GiB / v2 推定 19〜25 GiB(32 GB で足りる見込み)。

**Why:** 利用者の決め(決368 追補 4)。v1 は呼ぶ側から見て変えない。
**How to apply:** v1 の EC2 には読むだけ(書かない)。段 1 の後に同じ台本で v2 を採って比べる。関連 [[r367-single-entry-v2-endpoints-fed]] [[r365-test-env-fed]] [[ec2-kg-api-deploy-path]]
- 決368 追補 7: 外の道 /v2/v1/...・/v2/intake/ は人ごとの basic 認証・比べの道具の形・208 問は回す前に数と費用を諮る、を coord が可とした。v2 の EC2 は t3.2xlarge(CPU 8・32 GB)・200 GB の案を利用者に。**頼み = 段 1 の直後に、同じ台本(設計 §1-1)で v2 のメモリを実測する**(段 1 の合図を待つ)。
- 15:43 **段 1 の fed の分(rep 1543)**: v2 = kb-demo-ec2-v2(v2 の中で v1 の私設の番地を lo に持たせた・kg_api の容器名は v1 と同じ jrtokai-v9-kg-api)。v2 の凍結の記録 = 237 ファイル全部 v1 と同じ(57c8aad1bf3269c1)・像・口・設定の名・読み先の指紋も同じ・記録 r368/v2_kgapi_freeze_20261130-1535.json(e841314a4e89a406)。口の比べ(読み 30・LLM と書きと admin は当てない・台本は容器の中から 127.0.0.1:8600・鍵は外へ出さない)= 28 同じ・facets の vocab_snapshot_id は過程ごとの値(予定の差)・dkg/tree は起こした直後の STOP_BUDGET cold_start → 温まると同じ。メモリ(v2 温まった後)kg_api 2.91 GiB・Neo4j 4 つ 3.8 GiB・全体 6.2/15.4。**v2 の EC2 はまだ 4 CPU・15.4 GB・116 GB(t3.2xlarge ではない)**。見積りを 21〜27 GiB に直した。教訓: 遠くで回す台本は 1 行ずつ出す(最後にまとめて出すと時間切れで全部失う)・起こしたばかりの過程は模型の読み込みで 1 回目が遅い(文書の検索 v1 でも 68 秒)。
- 決368 追補 11: **段 1 合格**。v2 の大きさは利用者の決め(追補 8)で t3.xlarge・120 GB で始める(4 CPU・16 GB = 今の機械と合う)。fed の直した見積り 21〜27 GiB は段 3 の前に型を上げる時の目安。LLM の口と admin は段 2 の比べの道具で回す時に回数と費用を諮る。
- 2026-11-30 22:24〜23:24 **段 2 の fed の分**(設計 `docs/設計_決368_段2_v2の口の結び直しとv2の道_fed_20261130.md` 改訂 3 sha16 6925c01b022bca14・台本 deploy/r368/ の 6 つ・coord が全部打った = 追補 15〜17)。v2 の kg_api と MCP-UNI2 は自分の inspect から作り直して口だけ v2 の番地へ(**compose から作り直さない** = compose の側に AIP など 20 余りの設定が無い)・nginx は include /etc/nginx/r368/*.conf + v2.conf(/v2/ → kg_api・秘密の頭の照らしは v1 の mcp の vhost と同じ形)・v1 の名の古い vhost 2 つ(dify・mcp)を外して lo の仮の番地を外した・**今その番地は本物の v1 へ出る**・~/mcp は mcp.env を直し 6 つを退けた・v2 の nginx の今の設定は ~/r368/nginx_keep_20261130/(coord・sha16 b75f0d8171ad27f9)= **作り直さない**。v2 のディスクは v1 の写しなので、止まっている容器 29・compose の .env の類・前の作業の置き場に v1 の番地が残る(送り先の参照だけが危ない)。
- 比べの道具 `docs/eval/api_compare.py`(LLM の行・判定の段・上限・--from-dir)と束 3 つ。LLM なし 30 = 容器の中からも CloudFront の /v2 からも全部同じ(揺れる欄 neo4j_latency_ms・loaded_at を足した)。CloudFront の鍵は手元の ~/.config/jrtokai-mcp/kg_api.key(案 A・写さない)。**LLM の比べ(追補 18・利用者承認 L0 と L1)= 134 要求・約 6.6 USD**・L1 層化 30 問(07-28 と同じ ID)の判定 1 票 = v1 correct 21・partial 9 / v2 20・10・同じ 29・入れ替わり 1 = 段 3 の後の差を読む基準の揺れ(生成と判定の揺れを含む)。生成は bedrock-opus-5・判定は v2 の既定 bedrock-sonnet-4-6・キャッシュは v1 と v2 で共有に見えた(推定)。


## 索引の行の元の文(2026-12-18 に索引を短くした時に移した)

- [決368 v1・v2 並行提供(fed)](r368-v1v2-parallel-fed.md) — 今の EC2 = v1 凍結・新しい EC2 = v2・段 0 の凍結の記録 57c8aad1(237 ファイル・口 38)・段 1 合格(v2 は v1 と同じ・読み 30 は温まると同じ)・v2 は t3.xlarge 120 GB で開始・見積り 21〜27 GiB は段 3 の前の目安(11-30)
