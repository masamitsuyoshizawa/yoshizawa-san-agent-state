---
name: v2-origin-word-structure
description: V2 の合言葉(X-Origin-Verify)の作り: CloudFront の V1 と V2 は別の送り元で値も違う・V2 の nginx の設定は容器 jrtokai-demo-nginx の中の /etc/nginx/r368/v2.conf だけ
metadata:
  type: project
---

2026-12-24 23:5x に値を出さずに見た(追補 541)。CloudFront E33JTQCG5ZIX8K の既定の道は V1 の送り元、/v2/*・/mcp-uni2・/mcp-uni2/*・/health-uni2 は V2 の送り元。2 つの X-Origin-Verify の値は違う。V2 の nginx は容器 jrtokai-demo-nginx の /etc/nginx/r368/v2.conf(mount ではなく容器の中だけ)で、15 行目で照らし、39・51 行目で同じ値を MCP-UNI2 へ付け直す。上流の容器はこの頭を照らしていない(推定)。手順は docs/設計_V2の合言葉の取り替え_手順案_fed_20261224.md。

**Why:** 取り替え(追補 541)は PDF の差し替えの後に行う。値を読み直さずに進めるため、形だけ控える。
**How to apply:** 値の比べは台の上で真偽だけを出す(台本を置いて管で渡す)。[[mask-values-when-reading-config]]
