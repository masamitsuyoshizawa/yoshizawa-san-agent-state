---
name: review-new-port-per-guide
description: 確認の画面を続けて案内する時は、前と違う口の番号を使い、案内の文に「前の画面のタブは閉じてから開いてください」を足す(coord dec 2026-12-07 1455)
metadata:
  node_type: memory
  type: feedback
  originSessionId: c42f9a59-4a26-4d96-9af0-ad3a7261eb7b
  modified: 2026-12-07T05:55:29.474Z
---

続けて案内する時は、同じ担当でも案内ごとに口の番号(1897x)を替える。rep の案内の文に「前の画面のタブは閉じてから開いてください」を足す。

**Why:** 2026-12-07、暗黙知の疑いなしの回の案内 2 を案内 1 と同じ 18972 で出したら、利用者が答えたのに答えが 0 件だった(古いタブで答えた見込み・道具は古いタブの保存を受けないが、画面の帯で知らせない)。coord dec 20261207-1455(全員宛て)。

**How to apply:** 立てる前に LOCKS の 1897x の保持の行と `ss -ltn` を照らし、直前の案内と違う番号を選ぶ。答えの知らせが来ても、止める前に答えの数と終えた印を必ず数える([[tkb-round0-design-state]])。止めた直後の同じ番号は TIME-WAIT で PORT_IN_USE になる事もある。

追記(2026-12-09): 19010 は Windows の常駐アプリ(Logitech Options+ の logioptionsplus_agent・WebSocket++ で 426 を返す)と重なり、利用者のブラウザは WSL の review_kit に届かなかった。WSL の中の ss と playwright だけの確かめでは見つからない。番号を選ぶ前に Windows 側の `/mnt/c/Windows/System32/curl.exe` でも空き(返り無し)を照らし、立てた後に curl.exe に Sec-Fetch の見出し 3 つを付けて `Server: review_kit` を確かめる(立ち上げの直後は WSL から Windows への渡しが数秒遅れる)。
