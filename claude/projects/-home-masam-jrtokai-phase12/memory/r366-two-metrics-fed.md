---
name: r366-two-metrics-fed
description: 決366 追補 10・11(2026-11-27): 独立の 2 指標(指標 1 = 同種の事象の摘録を探せるか・95% / 指標 2 = 原因の候補)の fed の検討。MCP は B の事例を出さない・diagnose に外す欄が無い・LOO の問は札から組んだ文
metadata:
  type: project
---

決366 追補 10(利用者と顧客の合意 2026-11-26): 指標 1 = 同種の事象の事故摘録を探せるか(95% の目標)/ 指標 2 = 事故の事象から原因の候補を出せるか。一本化しない。追補 11 で pla・agy に続き fed・dkb・bkb にも独立の検討を頼まれた。fed の答え = `docs/検討_決366_独立2指標_fed_20261127.md`(sha16 3ceac8d3677d3963・rep 20261127-0024)。

- **確定の発見**: MCP の 3 つの口(8610・UNI・UNI2)は、どの版も `related_cases_B` を出さない(応答の 87% に在る)。LOO700 の判定の 5 件は採点の道具が組む(D-KB 上位 3 + B の事例 2・judge_loo700.py 248〜268 行)= MCP の利用者が見る 5 件と違う。
- `/v1/dkg/diagnose` に exclude_ids が無い = 口から指標 2 を自分抜きで測れない(`/v1/accident/similar` は exclude_ids を受ける)。
- LOO の問の文は場所 + 現象の札から機械で組んだ文(build_loo700_set.py)= 言葉のずれを測っていない・現象の型を正解にすると問と正解が同じ札。
- MCP-UNI は 1 手目は伏せない問を kg_api へ、2 手目以降は伏せて保存した現象の文を渡す(knowhow_store の save_session)。整形の上限は 8610 = 8000 字・UNI = 診断 3600 / 類例 2400 字・UNI2 = 8000 字。古い写しで候補の切れは 0/1,345。
- 推し: 95% は片側の正確二項の下限で「達成の確認」・点の値は「観測値」(pla の 2 段)。指標 2 は厳密一致(部位 + 様式)@5 主・@3 併記。

**Why:** 顧客に見せる数の定義と、口・MCP で利用者が見る物の一致が、これからの評価の土台になる。
**How to apply:** 指標の数を引く時は、どの口・どの 5 件で採点したかを併記する。次の手 = diagnose の試験専用の外す欄(人の承認)・口と MCP の表示の対応の照らし・決365 の比べの道具の ID の比べ。関連 [[loo700-baseline-judge-v2]] [[mcp-uni-ec2-deploy-r362]] [[r365-test-env-fed]]

**2026-11-27 01:35(決366 追補 16・利用者 = 全部推しどおり・両指標とも利用者に見せた上位 5 件で数える)**: 表 `docs/表_決366_口とMCPの表示の対応_fed_20261127.md`(sha16 c84e4cc7b2b6a83c・rep 0135)。**高・確定: MCP の 3 口の原因の候補の行に原因の名が出ない**(kg_api の候補は cause・cause_short で name・label・id 無し・MCP の format_diagnose は name/label/title/id しか読まない・MCP の試験の偽の応答は name/label を持つ)= 「1. , score=… | 出典: …」。直し = MCP の整形と kg_api の加法の名の欄の両方を推した。前の「247/532」は取り下げ(rev 0032: D 候補 3 未満の 38 問)。主に数える口 = MCP 8610 の道具の出力。

**2026-11-27 15:57(決366 追補 20・26)**: 見張りの台本 `docs/eval/display_watch.py` = 枝 fed-watch b973564f3(改訂 1・rev 1329 の要是正を直した・rev の再確認待ち・本体はまだ)。表示を候補ごとに読み戻して完全一致・⓪ 道具の道(8610 の道具の関数を偽の上流で・MCP の venv `~/jrtokai-mcp-server/.venv/bin/python` で回す)・止める rc1 / 未検証 rc2 / 通った rc0・live は手元の番地と名乗りの指紋・開発の群は台帳(dkb と bkb が作る)・UNI の上限 4,500 字(決366 追補 24)。**見張りの外の所見(確定)**: 口の actions_response の項は種類に関わらず全部「[ALERT / 緊急警告]」で出る(写しで 61.7% が通知・用具・処置)・項の prov も出ない → 諮り中。教訓: 照らしは「空でない」「部分一致」でなく、期待と完全一致で(rev が同点の入れ替えで捕まえた)。

**2026-11-27 17:38**: 見張り 改訂 3 = fed-watch 12649e1d3(rev 1603・1727 の要是正・MCP feeeef3 の振り分け = 種類の表記をそろえ読めない種類は緊急へ・非緊急の対処の節は最後・300 字で切る)。試験 68。写しの全件で ⑤⑦③② は外れ 0・最大 3,895 字。**新しい所見: 候補の cause(80 行)と prov_ref(75 行)の値に改行 → 候補の行が 2 行に割れる(5.9% の応答)・直し方は MCP の担当か dkb の決め**。警告の札は利用者の決め 甲(種類ごと)で MCP e8a127b → feeeef3 に入った(EC2 はまだ)。

**2026-11-27 18:36**: dkb の診断の口の評価用の除外(dkb-r366・schemas の任意の exclude_ids と dkg_router の頭の 2 行・追補 20 の利用者の承認)に合意。fed の構文木の固定の直し = 枝 fed-r366pin b626ca23e(test_dkg_tree.py の APPROVED に決366 の 2 行・120/120)。**dkb-r366 と同じ時に本体へ**(coord の合図待ち・rev の dkb-r366 の確認の後)。今の dkb-r366 c516b38d3 に重ねて 120/120。見張りの次の版 = live の道に dkb の meta.eval_exclusion(valid・complete・excluded_*_sha16・ledger_sha16・paths の札・誤りの札 eval_exclude_*)の照らしを足す(dkb rep 20261127-1835)。MCP で測る形 = 見張りが試験の環境へ除外つきで問い、応答を配った版の 8610 の道具の関数に通す(dkb 賛成)。
- 2026-11-30 18:18 dkb req 1815(rev 1258 の 2-2): federation.eval_read_files() を fed-r366reset 211b2b876 に(bec561742 の上・federation.py 4389497cacd5b371)。[(道, 必須か)]・必須 8(config 4 + data/dkb 4)・必須でない 11 + procedures の全部。試験 15(読む所の全部が一覧に入る照らし・指紋が替わる)・変異 2。dkb-r366 に重ねて _fed_read_files 真・指紋が替わる事を確かめた。rep 1818。
- 19:05 決366 追補 50(rev 1849 条件付き合格): dkb が一時の枝 r366-int に dkb-r366 caf8014f1・fed-r366pin b626ca23e・fed-r366reset 211b2b876 を取り込み、試験の後に本体を早送り = fed は合意(ack 1905)。
- 19:06 dkb が 3 枝(dkb-r366・fed-r366pin b626ca23e・fed-r366reset 211b2b876 = eval_reset_caches と eval_read_files)を本体へ早送り(本体 467255417・info 1906)。fed の木で federation 15/15・dkg_tree 120/120 を確かめた。GitHub へは coord。
