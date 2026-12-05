---
name: drawing-book-10-pages-expectation-dec338
description: 図面集の 10 頁の機器の期待を acc が先に凍結する(決338・決340)— 冊と頁・定義 D1〜D7・タイル 1 頁 6 枚・dgr の info は sha16 と頁だけを道具で取り出して読んだ
metadata:
  type: project
---

決338(2026-12-05 14:42)で、図面集の dgr が読んだ 10 頁の機器の期待を、acc が先に凍結する。決340 で機器の欄の定義 D1〜D7(acc rep 20261205-1443)と確かめの形(主図のタイルを 1 頁 6 枚、インクの濃さの 3 層から決めた種で選び、利用者がタイルの中の機器の名と番号を全部書く)を承認。決304 で、定義は頁の中の数え方(頁をまたぐ同一は関係の層)。

- 対象: 冊 07d3bc56554351be の頁 4・6・30・49・50・58、冊 bf14cfd8e91f197d の頁 9・10・11・63(PDF の頁の番号・dgr の info 20261205 から、本文を画面に出さず、16 桁と ASCII だけを道具で取り出した)。
- dgr の info 20261205-1448 から targets.json(data/acceptance/drawbook/・ASCII だけを道具で取り出した)。区画 = acc_drawbook_tiles.py(1.5 吋・1 頁 6 + 予備 3・種の札 20261208)。記入票 = acc_drawbook_form.py(make --stage trial|rest|all・sample --one)。実の代表の回 review/DRAWBOOK_20261205-trial(3 問・数え済み・字は 1366 で約 8〜12 画素)。合成の 1 問の見本を 8737 で配り中(LOCKS)。
- 画面は、決339 のとおり、agy の上限の間は Codex の CLI の代わりの点検を通してから配る(道具の在り処を coord に問うた)。
- 期日の案: 12-08 配り・12-09 凍結の info。修正版の確かめと重なればこちらを後に。

**Why:** 読みの値が連絡文・正本・デモに出る前に、独立の期待を作るため(受入の独立)。
**How to apply:** dgr の便は決212 のとおり開かない。必要な時は、16 桁と ASCII だけを道具で取り出す。acc は頁の画像を画面に出さない(数えるだけ)。関連: [[acc-do-not-read-dgr-reps-since-20261122-before-v20-freeze]] [[acc-yardstick-phase0]]

- 2026-12-05 16:37 決346(利用者): 全部を書かせる問いはやめる → 候補を出して違う所だけ直すか、選び。独立の候補 = acc_drawbook_cand.py(字の層 + tesseract・735323a)→ 機器の形 32/305 と低い。rep 1651 で案 A(このまま)・B(acc が Bedrock で抜き出し・新しいプロンプトの承認)・C(数を選ぶ)を諮った(推し B)。QA の 33 枚は選びの形で決346 に合う・Codex の点検 3 回で残り 3 つ(C9・C18・C27)を諮った。
- 17:01 決348 で案 B。指示文 drawbook_cand_v1.md(sha256 c71d443364e4cbab・下書きは scratchpad/prompt_draft/・承認の後に scripts/acc_prompts/ へ)を rep 1701 で諮った。承認の後: acc_llm.py に画像を添える口・acc_drawbook_cand.py に AI の段(1 区画 3 回・2/3 以上)・部品 0.10.4 の prefill_src・直す欄は needs に入れない(dgr の注意)。
- 17:2x 決349 承認・APPROVED 済み。acc_llm に画像の口(fbe12d2)・acc_drawbook_cand.py ai [--limit](c3bb5d5・ai_cands.json)。最初の 3 区画 9 回: 入力 6,687・出力 883・19 秒。残り 87 区画は coord の可を待つ。決350(人に問うのは迷う所の代表だけ)→ rep 1719 で「決まる・迷う・捨てる」+ 迷う型の代表 8〜12 + 自動の確かめ 5 区画を諮った。QA の 33 件は 8736 で配っている(判定の決まりと AI の判定を直す材料に使う)。
- 17:51 送り 270 回済み(入力 197,694・出力 39,499)。acc_drawbook_classify.py(469f1d5)→ classify.json: 自動 20 区画・迷う 40・決まる 11・near 11・ai3 97・ai2 18・miss 26・drop 255。rep 1751 で問い 15(代表 10〔ai3 4〕+ 確かめ 5)→ 決まりを当てる → 再確認 5 を諮った。次: 判断の後に記入票(acc_drawbook_form.py を候補の形に作り直す・部品 0.10.4 の prefill_src・直す欄は needs に入れない)。
- 決356 承認(代表 10〔ai3 4〕・確かめ 5・再確認 5)。記入票 = acc_drawbook_ask.py(e560bce)→ review/DRAWBOOKASK_20261205-first(15 問・数え済み)。Codex の点検 2 回目 28 合・C28 と C11 を例外として配ってよいか coord に諮っている。配る先は 8737(LOCKS を取る)。答えの後: 型ごとの決まり → 残りの 142 に当てる → 再確認 5 → 凍結の info。
