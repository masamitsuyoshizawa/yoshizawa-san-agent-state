---
name: v2-containers-use-instance-role
description: V2 の台の KG API と MCP-UNI2 は台の IAM の役割(IMDS)で Bedrock を呼ぶ・hop の上限を 1 にすると止まる(12-25 確定)
metadata:
  type: project
---

12-25 に読むだけで確かめた: V2 の jrtokai-v9-kg-api と jrtokai-mcp-uni2 は、鍵の環境の値も .aws も無く、boto3 の出所は iam-role。台の IMDS はトークン必須・hop の上限 2・IPv6 無効。公開のデモの箱は internal の網で番地へ届かない。nginx の網だけ断つ案 2 の部品は deploy/kg_api_v2/imds_block_nginx(rev・uix の 1 回目は要是正・台には未設置・利用者の許し待ち)。

**Why:** 前の記憶(「容器では台の権限は使えない」)と食い違い、tkb の文書の方が正しかった。
**How to apply:** IMDS を塞ぐ案は、hop の上限でなく箱ごとの道の断ちで考える。[[ec2-bedrock-fallback]]
