---
name: bedrock-aip-for-vision-call
description: 決244 で Bedrock はアプリケーション推論プロファイル(AIP)で呼ぶ・dgr の vision_call.py の bedrock-sonnet-5 は次に使う時に直す・ARN は data/private/aws_deploy/aip.txt だけ(2026-11-30)
metadata:
  node_type: memory
  type: project
  originSessionId: f2466b81-8151-4096-bceb-5b31bb9bd85d
  modified: 2026-11-30T08:32:47.666Z
---

2026-11-30、coord から知らせ: 会社の AWS の管理者の方針で、Bedrock はアプリケーション推論プロファイル(AIP)で呼ぶ(決244・main)。

**Why:** 管理者の方針。図面は第 5 回で区切った(決233)ので、急ぎではない。
**How to apply:**
- `scripts/drawing/vision_call.py` の bedrock-sonnet-5 を次に使う時に、sat-jrtokai-sonnet5 の ARN で呼ぶ形に直してから回す。
- ARN は `data/private/aws_deploy/aip.txt` から読む。コード・連絡文・docs・メッセージに書かない。
- 関連: [[llm-location-and-training-dec158]] [[bedrock-sonnet5-thinking-default-on]]
