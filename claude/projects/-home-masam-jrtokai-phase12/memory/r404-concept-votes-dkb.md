---
name: r404-concept-votes-dkb
description: 決370 追補 404・405 の旗 concept_votes(dkb)— 12-19 12:40 JST に V2 本番の kg_api へ切り替えた(rep 1247・既定 false・前の容器 jrtokai-v9-kg-api-pre-r404 を残す)・残りは fed の (B) = main への同じ足し
metadata:
  type: project
---

- 中身: V2 の /v1/dkg/diagnose に旗 concept_votes(既定 false)。真の時だけ鍵 similar_concept_votes = 近い事故 300 件の原因の札(merge を当てる)に 1/順位^0.7 × (1 + 3 × 現象の Jaccard) で票を入れた上位 5。置き場 deploy/kg_api_v2/r404_concept_votes/(本番の版に足した 3 つ・試験・run_ct.sh)。
- 本番の作りの値: K0 215・217・221 / KN 主 288・298・319(門を満たす)。
- 記憶: 最悪 anon +1,315 MB → available 516 MB(線 500・測りの揺れ 1,303〜1,315 の内 = 上とも下とも言えない)。「模型が載っている = 確定」は ckb M5 で強すぎと訂正(写像は 3 か所のどれかが読んだ事しか示さない)。本番は模型の頁を追い出し中(遅さの危うさ)。
- 待ち(2026-12-19 時点): ckb の実装の点検・fed の差分の見直し(req 1126)・利用者の判断(切替・現象の札の表を載せる・記憶の対策)。切替の台本はまだ無い(r379 の形で書く)。fed の (B) = main の kg_api/sources/ にも同じ足しを、切替の判断の後に。
- 手元の試験の DB は正本を読むだけ(前後の digest D-KG 27354365273cb606・B 415a98794dbbd1e2)。C と語彙は繋がないので、試し直しの間隔を試験の過程で長くして札を揃える。
- fed の見直しは合格(rep 20261219-1129)・条件 R1 = schemas・router・backend の 3 つを 1 回の作り直しで同時に当て、同時に戻す(router だけだと旗なしでも全部の diagnose が TypeError・test_r404_mix.py で確かめた)・当てる前と後と戻した後に 3 つの指紋を照らす。
- ckb B1(12-19): 実装は問いの札を診断の照合から取る(案 B)のに測りは uix の表(案 A)だった → 案 B の札は uix の表と 1,161 の文で全部同じ・値も同じ・口を通した U5 を足した(b498206eb・rep 1200)。照合が読むのは kb/data/dkb と語彙 DB(v4.0)で、D-KG の DB ではない。
- 切替(12-19 12:40:32〜53 JST・約 21 秒止まる・利用者の許し dec 1235)= ec2_r404.py で /opt/r370-cv404 の 4 つを mount で足した。照合は全部通った・切替の後の MemAvailable 5,175 MB(fed が戻し用 DB 3 つを止めた後)。木の口は起こし直した後の最初の呼び出しが準備中(cold_start)になる(前の容器は 16 時間木が呼ばれておらず、退避の呼び出しで準備が始まった = 前後の比べで木は字でなく形で見る)。戻す時は python3 ~/r404/ec2_r404.py rollback。
- 第 2 段(決370 追補 406・12-19): 物差しの封じ = r370_p2_stage2_seal.py(種 r370-p2-stage2-seal-20261219・K1 1,315/1,343・KN 346/335・K0 は全部調整用)・調整用の物差し r370_p2_stage2_measure.py(凍結の作りで K0 222・K1 387・KN 188・--orders・rkb の印 (c) も数える)。封じる側は段の終わりに 1 回だけ、coord の dec(本文に封じる側の sha16)で開ける。
- 決370 追補 407(12-19): B の札の読む時の寄せ = 共有の accident_diag_engine.py に旗 KB_CAUSE_MERGE(既定 切)・deploy/kg_api_v2/r407_b_merge_read/。点が割れる問い 181→0・B の当たり K0 +12・KN −2(向きが割れた)。ckb 点検と bkb 合意待ち(rep 1626)。手元の B 正本は 700 件・8,410 件は rev の neo4j-r370iso-b(読むだけで起こして止める・copy-b は起こさない)。
