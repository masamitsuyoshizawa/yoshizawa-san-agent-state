---
name: r411-equipment-layers-dkb
description: 決370 追補 411 設備の多重の層 段 0 の B の側(dkb・12-19)— 個体の名は B の Equipment の名でなく伏せた本文に在る(8,410 件で 2,233 件の事故)・層 0 に結べるのは 39 件だけ・踏切の所属駅は C の記録の 3.1% だけ(管轄の一覧が要る)
metadata:
  type: project
---

- 台本: knowledge_kb_v8/scripts/dkg/r370_equip_layers_b_s0.py(B を READ で読む・本文の字を正規表現で抜く・ckb の classify_tc 301c0dcc9 で型)・r370_equip_layers_join.py(ckb の C の層 0 の表と組む)・r370_equip_layers_run_isob.sh(iso-b を起こす・照らす・数える・止めるまで 1 つ)。記録 = git 外 r370/equip_layers_s0/<札>/b_records.jsonl。
- 数(rep 20261219-2241): 型の付く設備の名 1.9%・本文の字は 2,233 件の事故に 12,580 個・駅が台帳で決まる事故 14.0%(新しい事故の駅に ledger_match が無い見込み)・層 0 に結べた事故 39(C の連動図表は 20 駅だけ)・型で引き寄せる伸びの上限 K0 19・KN 5。
- 駅の名の揃え: C は「○○駅」、B は 199 中 22 だけ「駅」で終わる → 終わらなければ「駅」を足す。
- 踏切だけの事故 3,115 件(rep 20261219-2242・r370_equip_layers_crossing.py): 台帳に管轄の駅の欄は無い(ckb)= 所在駅間の 2 駅 67.0%・近い方の推定 38.8%(当たり 42%)・C の記録 3.1%(層 0 に 6 件)。全線の管轄の駅は別の資料が要る(利用者に尋ねる事を coord へ)。P1 への効きは未測定。関連 [[r404-concept-votes-dkb]]
- 段 1(決370 追補 414・12-20): 欄の置き場は bkb rep d3a-table-rev1 で bkb と dkb の 1 つの案 = Equipment.equipment_type(名だけの形)・INVOLVES の辺(駅で上がる型と駅)・Accident.equipment_text_types / _json(本文の字・R1・R2x・R3x だけ・R4 なし)と equipment_types(まとめの写し)・AT_CROSSING の辺の station_assign(record・候補 2 駅・推定)・Crossing の節には置かない(踏切の id が名だけ・1 つの節に最大 134 件)。B の Equipment の節点は共有(最大 104 件)。dkb の持ち分 = 積荷 equip_layer・digest の除外(節点と辺の欄)・LOO 646 の不変。書くのは利用者の承認・ckb の見出しと規則の表・演習・点検の後。
