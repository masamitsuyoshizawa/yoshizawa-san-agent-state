---
name: rig-temp-on-dev-shm-20261229
description: "台の通しの一時の物は /dev/shm の下(4 GB まで)・C の床 41,000 MiB・始めからの減り 1,000 MiB で止める(coord 12-29)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 009cd23e-1e68-4e9f-bf4d-4c27017dcb0e
  modified: 2026-12-29T04:26:13.887Z
---

台の通し(rig_v2stand_r665.py)の一時の物(版の木・put の HOME・TMPDIR)は /dev/shm の下の専用の置き場に置く。使ってよいのは 4 GB まで。終わったら自分が作った物だけを消す。

**Why:** 12-29 に、台の台本が版の木を全部の写し(1.1 GB ずつ)で R の下に切り、Ubuntu の仮想ディスクが 2 分で 2,208 MiB 増えた。一度増えると、消しても C には戻らない。Docker の仮想ディスクは増えていなかった。

**How to apply:**
- 枝 fed-r682 624287e7d 以降の台本では `R685_TREES` と `R685_HOME` に /dev/shm の下を渡す。そうすると版の木は要る所だけになる。
- 包みは、C が始めから 1,000 MiB 減るか、床の 41,000 MiB を割るか、置き場が 4 GB を超えたら、自分で止める。
- 台の箱 r665-v2stand は、止まっていると台本が「台の名の箱が手元に在る」で止まる。先に `docker start` する。
- /dev/shm に替えられない物は、始める前に、何を何 MiB 書くかを coord へ 1 行で伝える。

- **12-30 05:0x に coord が線を替えた**: 利用者が C を広げた(空き 約 612,000 MiB)。C の床 200,000 MiB・始めからの減り 30,000 MiB(ほかの担当の書きも入る数として)。/dev/shm の 4 GB はそのまま。負荷はほかの担当も使うので、待ちを長めに。前の線(床 41,000・減り 1,000)は、dkb の B の写しの控えの書きで fed の通しが止まった。

関連: [[c-drive-full-crashes-wsl]]
