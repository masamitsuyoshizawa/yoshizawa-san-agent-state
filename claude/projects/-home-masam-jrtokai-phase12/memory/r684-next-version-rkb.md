---
name: r684-next-version-rkb
description: 追補 684 の rkb の分(12-29)= 次の版は枝 rkb-r684 の 59e668682(決まり文句 16 種類・点検に合格・固定)・図形の字の計画は諮り待ち・aa365-reader は計画だけ
metadata:
  type: project
---

- 54928e3f4 は点検に合格した版で動かさない。次の版 = 枝 rkb-r684(作業ツリー ~/jrtokai-phase12-rkb-r684・sparse)の 59e668682。手元の箱の通しは合格・点検は uix・rev とも合格(12-29 14:22)・**公開まで動かさない**・fed が台で Excel の段を通す所。
- 図形の字を本文に入れる計画 = docs/計画_Excelの図形の字を本文に入れる_20261229.md(改訂 0)。作るのは利用者の許しの後。
- aa365-reader: 直すのは reader_aip.py の settings() だけ(ARN の sha256 を環境の値で受ける)。計画の許しまで作らない。起こす前に待ちの数を 2 回数える。
- 手元の PC の時計は 1 分に 0.7 秒ほど戻る事が在る(12-29 の測り)。

**Why:** 時計の戻りで、順や長さを time.time() で見る試験が 2 度外れた。
**How to apply:** 順と長さは time.monotonic() で測る。関わり [[r682-review-on-layout-rkb]]。
