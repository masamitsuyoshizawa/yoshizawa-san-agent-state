---
name: background-task-orphan-python-keeps-running
description: 背景の仕事が終わった(code 144)後も、子の python が親を失って 56 時間 CPU を使い続けた(12-20〜23・fed)
metadata:
  type: feedback
---

背景で起こした `python3 -`(phase12 の木の全部を再帰の glob で数える読むだけの台本)は、12-20 22:10 に仕事が code 144 で終わった後も、子の過程だけが親(/init)の下に残って走り続けた。12-23 01:3x に coord が見つけ(CPU 96%・約 56 時間・dkb の測りと取り合い)、fed が止めた。

**Why:** 仕事の終わりの知らせは、子の過程が消えた事を意味しない。広い再帰の glob(~/jrtokai-phase12*/**)は終わらないほど長い。

**How to apply:** 背景の仕事が終わったら(止めた時も)、`ps -eo pid,etime,pcpu,args | grep` で自分の起こした物の残りを数え、残っていれば止める。木の全部を再帰でなめる数えは、置き場を絞るか timeout を付ける。[[amp-background-no-notify-left-container-up]] [[watcher-must-terminate]]
