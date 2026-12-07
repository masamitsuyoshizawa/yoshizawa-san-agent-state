---
name: builder-change-regen-samples-manifest
description: 確認の束の作り手の道具を替えたら、合成の見本の作り直し・synthetic_manifest.json の generator.sha256 の置き直し・check・写しを同じ便で回す(替えないと load_registered が GENERATOR_SHA で止まり agy が要是正にする・2026-12-08)
metadata:
  type: feedback
---

合成の見本(docs/review_samples/<置き場>/)を持つ束の作り手の道具を 1 字でも替えたら、その便で (1) 見本を作り直す (2) synthetic_manifest.json の generator.sha256 と entries の sha256 を置き直す (3) check と写し(snapshot = load_registered が通る事)を回す。見せ方が替わらない替え(引数を足すなど)でも、見本の made_by が替わるので、合格の版と全欄を照らして「作り手の記録の外は同じ」を示す。

**Why:** 2026-12-08、段 2 の作りを直した後に合成の印の generator.sha256 を置き直し忘れ(agy 0109 高-2)、--purpose を足した後も段 1・伏せ過ぎの登録が古いまま(agy 0109 text3 の注意)だった。写しの道具は SnapError: GENERATOR_SHA で止まり、main に入れると test_rk_firstscreen が落ちる。

**How to apply:** 作り手の道具のコミットの直後に、4 つの見本をまとめて作り直す台本(scratchpad の regen_samples.py の形 = 作り直し・合成の印・check を 1 度に)を回す。合成の置き場の名は英字だけ 2〜8 字(snapshot の SYNTH_DIRS)、写しは在るファイルを上書きしない(消してから作る・消す時はファイルの名を字で書く)。関連: [[r370-full-intake-bkb]]
