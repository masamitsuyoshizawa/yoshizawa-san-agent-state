---
name: vocab-change-breaks-pinned-index-check
description: 承認の表の版を替えたら、その版の sha を照らす別の道具(横断検索の目録など)を grep し、AI に聞くと横断検索まで通してから載せる・決435 で東京の AI が止まった(2026-12-18)
metadata:
  type: feedback
---

2026-12-18: 決435 で系統の辞書を第 3 版にし、事例報告の検索だけを照らして手元と東京に載せた。横断検索の目録の照らし(library_search.py の checked())が辞書の sha16 を第 2 版に決め打ちしていて、「AI に聞く」と横断検索が 503/500 になった。利用者が「bedrock の呼び出しが失敗」と見つけた(記録の error_detail に訳があった)。東京は demo432 に戻した。

**Why:** 承認の表の版は、口のほかに、目録・指紋の照らしにも結ばれている。直した所の試しだけでは、ほかの照らしの外れが見えない。

**How to apply:** 表の版を替える時は、`grep -rn form_vocab\|sha16` で照らす側を全部探す。載せる前に、画面の主な経路(調べる・AI に聞く・/demo/library・原文)を 1 回ずつ通す。「Bedrock の呼び出しが失敗」は、ai_runs の _meta.json の error_detail を先に見る。関連: [[cloud-redeploy-check-store-counts]]。
