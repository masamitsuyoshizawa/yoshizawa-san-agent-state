---
name: bedrock-aip-env-before-calls
description: 手元で Bedrock を呼ぶ前に AIP の対応表の環境を当てる(決369・2026-11-30 から)
metadata:
  node_type: memory
  type: project
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-11-30T15:49:52.120Z
---

決369(利用者の承認): 今のアカウントの Bedrock は、モデルごとのアプリケーション推論プロファイル(AIP・タグ CmBillingGroup=sat-jrtokai)を通して呼ぶ。手元で Bedrock を呼ぶ台本を回す前に、`source /home/masam/jrtokai-phase12/knowledge_kb_v8/data/private/r369/aip_env_tokyo_20261130.sh` を当てる(東京の 12 種の対応表・値は写さない・連絡に書かない)。本体 be51a3813 以後の共有の呼び口(kg_api/kb/scripts/llm_providers.py)は、これで AIP を通る。

2026-12-01 追記: 推論 KB の読み手 B(global.openai.gpt-6.1-sol)の AIP を足した新しい版 `aip_env_tokyo_20261201.sh`(13 種・sha16 8c50a039867a2bb9)を作った。11-30 の版も残す。手元から AWS を触る時、saml2aws のログインは profile `default` に入る(`sandbox` は古い資格のまま)= `--profile default` で末尾 4458 を照らす。AIP の ARN の区切りは `:application-inference-profile/`(スラッシュでなくコロンの後)。create-inference-profile の description は英数字と ` _-:.` だけ(括弧は不可)。

**Why:** 2026-11-30 に、東京の既定の jp Sonnet 4.6 が数時間で 82 回、AIP を通らずに呼ばれていた(coord info 20261130-2154・本 PJ の手元の台本と見られる)。dkb はその日に LLM を呼んでいない(過程も無かった)。

**How to apply:** dkb の台本は全部 llm_providers を経る(boto3 をじかに呼ぶ台本は 0・11-30 に照らした)。対応表に無いモデルを使う前に coord へ。判定器を AIP で回す時は、記録の model_id を名のまま残し、固定の束で今の判定との一致を数える(rep 20261130-1734)。[[ec2-bedrock-fallback]] [[bedrock-invocation-logging-sandbox]]
