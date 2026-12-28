---
name: r662-customer-package-tkb
description: 追補 662・顧客(AutoAccr の API と MCP を使う側)へ渡す説明の一式の状態
metadata:
  type: project
---

第 1 版の下書き = 3c8353f69(docs/V2_登録の試し_顧客一式_20261228・ZIP は ~/.local/share/r662_customer_package_v1/)。rkb f30b173a4 の前の形の受け口に見本を通して合格・1 回目の点検は要是正で、自分の側は直した(f706086ae より後)・2 回目は rkb の直した版と合わせてから。接続先・鍵・画面の番地は空。通しは test_old_door.py。
**Why:** 利用者の決めで、機械の登録の API・MCP は顧客の側が使う。前の形(X-API-Key / Bearer + register_accident_docx)のまま試しに出し、顧客の直しは接続先と鍵だけにする。鍵は試し専用で、本番に替える時に使えなくする。
**How to apply:** V2 への反映・鍵の発行・WAF・社外への送付は許しに含まない。エージェントの開発者向けは別の一式([[r655-agent-package-tkb]]・第 4 版は中継ごとの鍵が入ってから)。

送る先は 見本/接続先.txt だけ。値が決まったら `make_package.py <出す先> <接続先>` で入れる(値は git と便に書かない)。

2 回目の点検は 2 人とも条件付き合格(12-28 15:10)。指摘は 09f20381c で直した。**3 回目は、rkb の受け口の最後の版と接続先が決まった後に、配る形で 1 回だけ頼む**(coord の指示。それまで頼みを出さない)。
