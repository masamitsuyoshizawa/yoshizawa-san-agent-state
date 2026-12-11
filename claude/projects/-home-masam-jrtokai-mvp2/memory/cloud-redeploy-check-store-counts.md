---
name: cloud-redeploy-check-store-counts
description: クラウドの載せ替えの後は 6 店の節点・辺・dump の指紋を手元と照らす・店のボリュームが古いまま残り A と V が第 1 版のままだった(2026-12-12)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-12-11T15:47:11.790Z
---

2026-12-11〜12: 修正版の束 bundle_r2 をクラウドに載せ、外から 401/200・版・系統・AI に聞くだけを照らして案内した。利用者が「手元で出る事例報告がクラウドで出ない」と見つけた。訳は 2 つ: compose の状態の置き場が第 1 版を指していた・店の入口が /data/.kgb_loaded の有る時に dump を読まず、A と V が第 1 版のまま残っていた(kgb c0482d75 で指紋が違えば入れ直す形に直した)。

**Why:** 口の版の字と画面だけでは、店の中身の食い違いは見えない。

**How to apply:** 載せ替えの後に、店ごとの節点と辺・/data/.kgb_loaded と束の dump の指紋・/v1/version の graph digest・事例報告の検索を、手元と並べてから利用者に案内する。前の店は /var/backups に写してから入れ直す。関連: [[cloud-demo-dec243-state]]。
