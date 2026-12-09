---
name: windows-port-19010-logi-options
description: Windows の 127.0.0.1:19010 は Logitech Options+ の常駐(WebSocket++)が取る・確認の画面の口は Windows 側からも確かめる
metadata:
  type: reference
---

2026-12-09: 確認の画面 19010 を利用者のブラウザで開くと HTTP ERROR 426 になった。Windows 側の curl.exe で開くと `426 Upgrade Required・Server: WebSocket++/0.8.2` = Logitech Options+ の常駐(logioptionsplus_agent)が答えていた。WSL の中では review_kit が 303 を返すので、WSL の中の確かめだけでは見つからない。

**How to apply:** 確認の画面の口を立てたら、`/mnt/c/Windows/System32/curl.exe -s -i -H "Sec-Fetch-Site: none" -H "Sec-Fetch-Mode: navigate" -H "Sec-Fetch-Dest: document" http://127.0.0.1:<番号>/` で `Server: review_kit` が返ることを確かめてから案内する。19010 は使わない。WSL の中の curl は Sec-Fetch の見出しが無いと 403 になる(道具の守り)ので、それを異常と読まない。[[review-new-port-per-guide]]
