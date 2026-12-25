---
name: aws-credentials-expire-user-refreshes
description: 手元の Bedrock の認証は一時の物で期限が切れる・更新は利用者だけ・回す前に期限と部品の置き場を確かめる
metadata:
  type: project
---

手元の AWS の認証(`~/.aws` は Windows 側への symlink)は一時の物で、切れると Bedrock が 403(security token … expired)を返す。2026-12-22 17:32 に、決459 の段 4 が最初の 1 問で止まった(最後の更新は 12-21 11:08・費用 0)。

**Why:** 更新は利用者の手元の作業で、セッションからはできない。ほかの認証で代えない。

**How to apply:** Bedrock の承認された回を始める前に、認証のファイルの更新の日時を見て(中は読まない)、古ければ先に利用者に更新を頼む。`agent_bedrock` を使う時は、部品の置き場 `data/private/coordx/v23/bedrock_deps` を sys.path に足す(8747 の起動の命令と同じ・venv には anthropic が無い)。関わる物: [[kgb-8747-restart-procedure]]・[[demo-walkthrough-ai-runs-need-dec-cap]]

8747 は、最初の「AI に聞く」の時に認証を読み、止めるまで持つ(anthropic の部品が boto3 の Session を控える)。使った後に切れたら、利用者の更新の後に 8747 の立て直しも要る(2026-12-22 に作りを読んで確かめた)。
