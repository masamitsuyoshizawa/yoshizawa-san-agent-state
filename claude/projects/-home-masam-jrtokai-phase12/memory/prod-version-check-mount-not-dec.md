---
name: prod-version-check-mount-not-dec
description: 本番の版は dec の「手元版」でなく、実機の容器の中のファイルを取って照らす(12-18 に v2 の app.py を 73f095d9d と同じと誤り、fed が止めた)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-18T03:39:43.106Z
---

2026-12-18、v2 本番の cold start の直し(決370 追補 377)で、coord は dec 0158 の「手元版 73f095d9d」と main の app.py の差が 0 なのを見て、「本番 = main」と書いた。実際の本番の app.py は /opt/r370-resolve0158/app.py を読み取りで mount した pla の版(sha16 5e0dd4fc01934009)で、125 行違った(READ 包み・tacit・intake・agent の登録が無く、accident_stages と _st.fetch・KG_EQ_SINGLE_READ が在る)。fed が切替の前に容器の中のファイルを取って比べ、止めた。

**Why:** v2 の配備は pla が git の外の版を mount で載せており、dec に書いた版は「手元で作った元」に過ぎない。

**How to apply:** 本番に直しを出す依頼・決めを書く前に、実機の容器の中のファイル(docker exec で取る・mount の元)の指紋を取り、git の版と照らす。照らしていない時は「本番の版は未確認」と書く。担当への頼みには「本番の版を取って基にする」を入れる。関連 [[r368-v1-v2-parallel]] [[hash-from-git-log-only]] [[recreate-from-config-image-loses-docker-cp-updates]]
