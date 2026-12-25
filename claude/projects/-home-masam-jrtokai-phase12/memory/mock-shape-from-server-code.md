---
name: mock-shape-from-server-code
description: 合成の先(API の役の作り物)の返りの形は、ガイドや自分の思い込みでなく、動いている版のコードから書き起こす
metadata:
  type: feedback
---

合成の先・ガイド・見本のコードを同じ思い込みで作ると、試験は全部通るのに、実の API で初めて形の違いが出る(12-25・V2 の query の results は行の組の並びでなく columns・rows の表だった)。
**Why:** 作り手の思い込みを試験が写すだけになる。200 で届く「引けなかった」(meta.available = false・results = null・診断の uncertainty の文)も「0 件」に見えていた。
**How to apply:** 返りの形はコードの行つきの表にし、合成の先と機械で照らす(枝 tkb の deploy/r555/shapes/check_shapes.py)。飾り(decorator)や後から足す層も読む(accident_ids は accident_stages.py の endpoint が足していた)。旗で付く欄は既定の値を見てから書く。関連: [[r533-demo-webui-tkb]]
