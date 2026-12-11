---
name: agy-web-search-in-sandbox
description: agy(1.5.21・gemini-4-neon-high)は空の許可の一覧と --sandbox でも web の検索と命令の実行をする・絵から読んだ名の字を検索の問いに入れた・実の資料を送る前に合成で道具の名を必ず見る(2026-12-11・dgr・rep 1617)
metadata:
  type: project
---

2026-12-11、図面集の機器の読みの合成のタイル(架空の名)を agy に 2 回送った。2 回目は read_file のほかに run_command 6 回・search_web 13 回を使い、検索の問いに絵から読んだ名の字をそのまま入れた。許可の一覧を空にした呼び方(p1_send.command・--settings の allow []・--sandbox)でも止まらなかった。実の資料で起きると、顧客の字が LLM の相手の外(検索)に渡る。dgr は実の頁を agy に送るのを止め、2 種で送る案 A と、道具を閉じる呼び方を合成で探す案 B を rep 20261211-1617 で諮った。前の実の agy の回 538 回では検索 0・外の道具 1(run_command・採っていない)。

**Why:** 決めた道具の外の回は「採らない」だけで、送った字が外へ出る事は止められない。送りの前の門は回の後の判定で、持ち出しを防ぐ門ではない。

**How to apply:** agy に実の資料を送る回は、同じ呼び方で合成を 2 回以上送り、tool_names に read_file の外(特に search_web・browser_*)が 0 の事を確かめてから始める。1 回でも検索が出れば、実の送りを始めない。agy の版が変わった時も測り直す。関係: [[llm-location-and-training-dec158]]・[[name-tables-llm-read-stage4]]
