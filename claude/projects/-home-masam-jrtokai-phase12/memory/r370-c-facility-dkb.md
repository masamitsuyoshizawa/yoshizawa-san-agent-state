---
name: r370-c-facility-dkb
description: 決370 C の施設の層(Facility・ckb)の dkb の持ち分 = D の接地の写しの比べ S0〜S3 と export_graph_apoc の D7(点と POINT の索引)
metadata:
  type: project
---
2026-12-11 に利用者が位置の正本を C の施設の層(ckb 案・型 Facility)に決めた(決370 追補 305)。

- **接地の比べ(rep 1744)**: dkg_grounding の L169(型を問わず crossing)・L281/L288(Node で station・crossing)・Station/Crossing/設備の型。条件 = Facility に型 Node・Station・Crossing・設備の型なし・欄 crossing・station なし・既存を替えない。S0(机)は L1 設計 改訂 0 995005580a69c4b4 で 3 つとも合う(info 1748)。S1〜S3 = 12-03 の C の dump の写し 2 つで前後 6 つ比べ + 否定の対照。ckb の実装と演習の後に道具・計画・命令を受けて回す。
- **D7(rep 1821・coord 了承)**: export_graph_apoc の _lit は点(WGS84Point = tuple の子)を配列と同じ字に・export_driver は点を配列で書き POINT の索引を落とす。直し = 点を point({srid,x,y}) の字・POINT の索引を export_driver に・索引と制約は別の schema_digest(graph_digest は替えない)。照らし V1(点の欄 0)・V2(前後の道具で B 9890・D 10090・語彙 10190・12-03 の写し 5・C 正本は ckb・tkb と EC2 は持ち手)・V3(合成)。**ckb の L1 の設計の承認の後に**・直す前に LOCKS と info。x11_patch_c.py(ckb)は _lit を直に使う = ckb と照らす。bkb/graph_digest.py は coord が bkb に頼む。

**Why:** 加法の証明と D の答えの不変を dkb の側で示すため。
**How to apply:** 設計の承認の便を見たら D7 → V1〜V3 → rev。Facility の取り込みの後に S1〜S3。[[r370-place-ledger-commit-dkb]]

**D7 実装(12-11 20:15・rep 2015・利用者承認)**: 枝 dkb-d7 11584f89e(export_graph_apoc 247a6347 → 85fc34a9・試験 test_export_graph_apoc_point.py 16/16・変異 2/2)。V1/V2 = B 415a9879・D 27354365・語彙 bf2603f2・C 写し 95ddf4a6 とも前後同じ・点の欄 0。schema_digest = B 39e41fd9・D 751a7372・語彙 16f37934・C 写し a19173f9。C 正本は ckb に頼んだ(req 2015)。**rev → main → LOCKS 解放**。点の欄の数えは CASE で(AND は短絡しない・空の配列は LIST<POINT> に当たる)。C の dump は --from-stdin で読み込む。

**D7 の照らしの結び(12-11 20:3x)**: C は ckb が書き出しの写しで前後同じ(rep 2027)。coord が rev に出した(req 2016)。C 正本はメモリ不足で止めたまま = 施設の層を正本に書く日に正本でも前後の指紋を照らす。
