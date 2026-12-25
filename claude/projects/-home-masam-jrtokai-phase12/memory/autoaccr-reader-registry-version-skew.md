---
name: autoaccr-reader-registry-version-skew
description: AutoAccr の読み手の容器 aa365-reader と API は、同じ部品を mount で当てないと版がずれる(12-18 に見つけ、同日 23:15 の反映でそろえた)
metadata:
  node_type: memory
  type: project
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-18T14:17:03.981Z
---

2026-12-18 に、aa365-reader の registry.py が像の中の版(sha16 3ebd4db013055a3f)で、API の mount の版(636452961c4fa745)とずれていた(読み手が押す edition も API の KIT_FORM に当たる古い版)。同日 23:14〜23:15 の反映(決370 追補 383・384・/opt/aa356/fix384)で、API と読み手に同じ 11 個の部品(registry・reader_worker・review_docx・v7_reader・office_print・server・画面の 3 つ・キットの 2 つ)を mount で当て、指紋がそろった(registry 227b38217508c02d = fed-aa eafb0c326 の版)。

**Why:** API の mount だけを差し替えると、読み手が古い registry と古い edition のまま同じ DB に書く。名伏せの層の同じさ(追補 380 の教訓)も崩れる。

**How to apply:** AutoAccr の部品を反映する時は、deploy/autoaccr_r370/ec2_aa384.py の形で API と読み手の両方に同じ mount を当て、切替の後に両方の容器の中の指紋と、読み手が押す edition が API の detail で受ける版である事を照らす。docker run は Entrypoint に 1 語しか渡せないので、作り直すと Entrypoint と Cmd の分け方が見かけだけ替わる(走る命令は同じ)。関連 [[new-path-masking-parity-check]]・[[prod-version-check-mount-not-dec]]。
