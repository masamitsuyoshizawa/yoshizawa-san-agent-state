---
name: source-file-extension-replaced
description: DB の元のファイル名は 8,062 件で拡張子が .pdf に替わっている(原本は Excel)。原因は stage1.py が、いつも .pdf を足す事。元の名を答える時は受け取りの台帳を見る
metadata:
  type: project
---

2026-12-26 に、利用者に元のファイル名を聞かれて DB の値(.pdf)を答え、受け取りの台帳で .xlsx と分かって訂正した。初めの 700 件は、名の頭に「種別__」か「追加と日付」も足されている。

**Why:** 元のファイル名は、どの段でも替えない決まり(追補 602)。
**How to apply:** 直しの書き込み(追補 642)が済むまでは、`accident_kb_v7/data/incoming/*/inventory/inventory.v2.jsonl` の名を正とする。ACCR の番号は acc の番号と違うので `r483_local/map.jsonl` で引く。[[source-file-names-never-masked]]
