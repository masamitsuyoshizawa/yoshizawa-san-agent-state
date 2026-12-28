---
name: v2-reader-no-restart-aip-two
description: V2 の今の登録の読み手 aa365-reader は、起こし直すと起きない見込み(当たる推論プロファイルが 2 つに増えた・12-28)。V2 の台も箱も、直すまで起こし直さない
metadata:
  type: project
---

2026-12-28 に確定: reader_aip.settings()(コミット fe8cd842f)は、名と状態で当たる推論プロファイルが「ちょうど 1 つ」の時だけ通る。V2 では 2 つに増えていて、登録の試しの読み手が起きて 2 秒で終わった。今の aa365-reader は 1 つだった時に起きて動き続けている。

**Why:** V2 の台か aa365-reader を起こし直すと、今の登録の読み手が起きない見込み(推定)。検索とデモの画面には効かない。
**How to apply:** 直しを利用者に諮って入れるまで、V2 の台と aa365-reader を止めない・作り直さない。新しい箱には、名で探さず、承認済みの対応表(決369)の 1 つを KG_BEDROCK_AIP_MAP で渡す。関連: [[r369-bedrock-aip-fed]]・[[r655-registration-trial-fed]]
