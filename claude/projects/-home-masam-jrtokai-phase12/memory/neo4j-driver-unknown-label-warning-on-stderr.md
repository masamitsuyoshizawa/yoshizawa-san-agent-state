---
name: neo4j-driver-unknown-label-warning-on-stderr
description: Neo4j の Python ドライバ 6.1.0 は DB に無いラベルを照会すると JSON でない警告を標準エラーへ 1 行出す — 空の DB での最初の 1 回だけ、JSON 行のログを読む試験や工程が壊れる
metadata:
  type: feedback
---

空の Neo4j(立て直した一時 DB・まだ書いていない正本)で、まだ無いラベルを照会すると、ドライバ 6.1.0 が警告を JSON でない 1 行として標準エラーへ出す。ラベルが一度でも作られると出ない。

**Why:** 2026-11-02 に暗黙知の演習の一時 DB を立て直した直後、test_stage2 の W 節だけが JSONDecodeError で中断した(81/82)。2 回目以降は合格し、変更とは無関係だった。一時 DB へ未登録のラベルの読み取りの照会を 1 本投げ、標準エラーへ JSON でない 1 行が出ることで確かめた。

**How to apply:** 空の DB での最初の実行だけが落ちたら、まずこの行を疑う(変更のせいと決めつけない・`json.loads` を包んで読めない行を出す道具で確かめる)。工程のログの規律(stderr は JSON 行だけ)に対しても同じ穴になるので、正本の最初の書き込みの前に、ドライバの通知を切るか工程の側で受けるかを決める。関連 [[tkb-round0-design-state]]。


(索引から移した説明・2026-11-07)
[空の Neo4j でドライバが stderr に非 JSON の警告](neo4j-driver-unknown-label-warning-on-stderr.md)(最初の 1 回だけ JSON 行のログが壊れる)

2026-11-21 にも同じ形で再び起きた(P2 の試験の基の側・81/82 → 回し直して 101/101・info 20261121-2356)。そのとき P2 の rep に「原因は調べていない」と書き、自分の前の 2 回の報告(rep 20261103-0103 §7・rep 20261107-0146)を見落とした。**空の DB の 1 回目の JSON の例外を報告する前に、この覚えと前の rep を引く**。db.py の通知の穴は 11-21 時点で開いたまま(正本の最初の書き込みの前に直す・計画と承認の後)。

**2026-11-29 に原因を確かめて直した(tkb・決367・rev 20261128-1322 §3-1)**: 中身は GQL 状態 01N52(類 UNRECOGNIZED・「性質 `id` がまだ無い」)の通知で、ロガー `neo4j.notifications` が WARNING で出し、ハンドラが無いので最後の手段の出力として標準エラーに 1 行ずつ出る。出どころの 1 つは共有の export_graph_apoc.graph_digest(自分のドライバを作る)なので、session の設定(`notifications_disabled_classifications=[UNRECOGNIZED]`)だけでは止まらない。暗黙知の db.py は、その類だけを落とすロガーの絞りを足した。記録の引数は `NotificationPrinter` で、通知は `.notification` に在る(`record.args[0].classification` を見ても空振りする)。照らし方 = 空の DB を立て直して同じ流れを 1 回回し、JSON でない行を数える(2 回目は 0 になるので、必ず空の DB の 1 回目で見る)。

**11-30 の追記**: 共有の kb_conn.driver は notifications_min_severity=OFF を既定で入れるので、kb_conn 経由の照会は通知を出さない(session の設定は空振り)。暗黙知は rev 1957 の後、通知を切らずに値の無い JSON の札(DB_NOTIFICATION・類・GQL_xxxxx)へ替えて残す形にした(類を丸ごと落とすと、空の DB の既知の通知と誤った性質の名を分けられない)。
