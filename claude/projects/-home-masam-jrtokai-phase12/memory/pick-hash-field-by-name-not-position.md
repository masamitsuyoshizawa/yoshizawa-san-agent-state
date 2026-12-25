---
name: pick-hash-field-by-name-not-position
description: 索引の指紋は欄の名で選ぶ・「bytes と name 以外の最初の欄」と並びで選んで before_sha256 を読み、V2 の 408 件を「別の事故の PDF」と誤って疑った(12-24)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T12:29:05.697Z
---

2026-12-24 21 時台、ckb の頼みで V2 の事故 PDF の対応表を手元の 2 つの版(uix の release/layout・pdf_499c)の index.json と照らした。指紋の欄を `next(k for k in v if k not in ("bytes","name"))` と並びの最初で選んだ。layout の索引は欄が bytes・name・sha256 の 3 つで正しく読めたが、pdf_499c の索引は before_sha256・bytes・name・sha256 の 4 つで、最初の欄の before_sha256(前の版の指紋)を読んだ。408 件が「どちらの版とも違う」と出て、coord に「V2 で別の事故の PDF が返っている恐れ」と疑いを送ってから、欄の一覧を数えて誤りに気づき、取り下げた。正しい sha256 では 8,002 + 408 がちょうど一致(34 件は同じ中身の重複の事故 17 組)。

**Why:** 索引の形を 1 つの版(layout)で見て、ほかの版も同じ形だと決めつけた。欄の名を見ずに並びで選んだ。
**How to apply:** 指紋・版の欄は必ず名(`v["sha256"]`)で選ぶ。2 つ以上の索引を比べる前に、それぞれの欄の集まりを `Counter(tuple(sorted(v)))` で数えて見る。「全部違う」「全部合わない」のような極端な数が出たら、異常と書く前に、比べた欄と、自分の比べ方を先に疑って 1 件の中身を確かめる。関連 [[same-pattern-agreement-is-not-verification]]
