---
name: mask-values-when-reading-config
description: nginx の設定・環境の値・*.env・docker inspect は、要る行だけを名で選び、値は出す側の命令の中で伏せてから出す(12-24 に秘密の頭の値を画面に出した・12-23 の API の鍵に続いて 2 度目)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-24T03:09:33.310Z
---

nginx の設定・環境の値・`*.env`・`docker inspect` を読む時は、次の 2 つを守る(coord の指示 2026-12-24)。

1. 全体を cat しない。要る行だけを、名(location・設定の名・環境の値の名)で選んで出す。
2. 値が付く行は、出す前に、出す側の命令の中で伏せる(例: `sed -E 's/(X-Origin-Verify|KEY|SECRET|TOKEN|PASSWORD|_PW)([" =:]+)[^";]*/\1\2(伏せ)/I'` を通してから出す・環境の値は `sed -E 's/=.*/=…/'` で名だけにする)。番地も伏せる。

**Why:** 2026-12-24 の追補 507 で、待ちの上限を見るために V2 の nginx の /mcp-uni2 の location を `sed -n 40,60p` で出し、CloudFront からの秘密の頭(X-Origin-Verify)の値が fed の画面の道具の出力に出た。12-23 の API の鍵に続いて 2 度目。ファイル・git・連絡には書いていないが、利用者に知らせた。値を替えるかは利用者の決め。

**How to apply:** 設定を読む前に「出すのは名と、値を伏せた行だけか」を照らす。済みの出力を探し直して、もう一度画面に出す事はしない。[[b8410-env-set-a-locks-out-9890]] [[lessons-index]]

- **3 度目(2026-12-24 21:5x・fed)**: V2 の nginx の r368/v2.conf の行を、sed で値を伏せてから出すつもりで読んだが、シェルの引用符の入れ子で伏せの式が効かず、x-origin-verify の値がそのまま画面に出た(git・連絡箱には書かず、coord に申告し、取り替えを諮った)。**伏せの式を信じて行そのものを出さない。** 値の在る行は、Python で読み、名と「在る・長さ・頭 0 字」だけを出す。`sed` の置換で伏せる形は使わない。
- **4 度目(2026-12-25 10:0x・fed)**: V2 の nginx の server の段を `sed -n` で出し、`grep -v key` で絞ったつもりで、X-Origin-Verify の値が画面に出た(語の一覧で絞る形の穴)。coord に申告し、取り替えの用意に入った(追補 541)。**今は `deploy/kg_api_v2/r541_origin_word/show_masked.py`(枝 fed 4cada30ad)を通してだけ読む**: どの行も指令の名だけ・引数は字数・見せるのは location の道と listen の番号だけ。`sed`・`grep -v` で絞った設定の行を出さない。
