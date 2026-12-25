---
name: new-path-masking-parity-check
description: 受け付ける道を広げる直しは、新しく回る道の名伏せが既存の道と同じかを点検の観点に必ず入れる(12-18 AutoAccr で Word の DOCX が名伏せ 0 のまま 2 件登録された)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-18T06:33:26.676Z
---

2026-12-18、AutoAccr で Word の DOCX を受け付ける直し(決370 追補 378)を 14:43 に出した。Word の DOCX が回るようになった確認ありの読み(review_docx.reviewed)は、名伏せの候補を document.prepare の規則だけで付け、AIP の氏名抽出・V7 の規則・補完辞書・name_scrub(読み手 reader_worker だけに在る)を通らなかった。点検の観点に「新しく回る道の名伏せが手動の経路と同じか」が無く、fed・ckb・coord の誰も照らさず、名伏せ 0 のまま 2 件が登録された(利用者が気づいた)。追補 380 で戻し・取り下げ。

**Why:** 「受け付けるか」「字を落とさないか」だけを観点にすると、受け付けた後の名伏せの層が別の道に分かれている事を見落とす。

**How to apply:** 受け付ける形・経路を広げる直しの点検の依頼には、(1) 新しく回る道で名伏せの全部の層(規則・辞書・NER/LLM の氏名抽出・name_scrub)が呼ばれるか (2) 実の見本で、既存の道と新しい道の印の数を並べて比べる、を必ず観点に入れる。数が 0 なら出さない。関連 [[masked-v7-rescrub-before-llm]] [[verify-sent-payload-not-source]] [[prod-version-check-mount-not-dec]]
