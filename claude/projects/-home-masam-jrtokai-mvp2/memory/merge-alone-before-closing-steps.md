---
name: merge-alone-before-closing-steps
description: 取り込みの git merge は単独の呼び出しで回し、競合を見てから閉じる注記とコミットへ進む(2026-11-01・coord・6dd946c)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2112c51c-7795-468b-b1eb-6be18b1f709b
  modified: 2026-11-01T15:16:28.210Z
---

`git merge` を、閉じる注記の Python と && でつなぎ、索引の再生成とコミットを ; でつないだ。INDEX.md が競合すると merge が止まり、&& の先の閉じる注記は飛ばされた。それでも ; の先は走り、競合を残したままの取り込みが「info を閉じる」という名のコミットになって、main まで進んだ(6dd946c・後の 87a0ddf で閉じ直した)。

**Why:** && の連なりは失敗で止まるが、; の後は走る。merge の途中(MERGE_HEAD あり)の `git commit` は、黙って取り込みのコミットになる。
**How to apply:** coord の取り込みの手順では、merge を 1 回の呼び出しにして終了の値と `git status` を見る。閉じる注記・索引・漏れの検査・コミットは、その後の別の呼び出しで行う。[[pipefail-before-chaining-checks]] と同じく、確かめを一続きにしない。

**追補(2026-11-02・kgb):** 頭ではこの規則を知っていたのに、LOCKS の予約の Python とコミットを、`git merge main &&` の後ろにつないで回した。status の行の競合で merge が止まり、&& の先は走らなかったので害は無かった。急いで手順をまとめるときほど、merge だけを先に 1 回で回す。

**追補(2026-11-01・決36):** 競合を解いた後、MERGE_HEAD が残ったまま dec を書いて一緒にコミットした。その結果、件名が「comms: 決36…」の取り込みのコミット(親が 2 つ)ができた。main へ進める前に気づき、件名を merge に直した(16f5e22)。競合を解いたら、まず取り込みのコミットを「merge: …」の件名で単独で作る。dec や閉じる注記は、その次のコミットにする。

**追補(2026-11-13・kgb):** `git merge main 2>&1 | tail -1 && python3 …` と、merge の出力を tail に通してから && でつないだ。pipefail が無いので、競合(LOCKS.md)でも && の先が走り、LOCKS の解放の書き換えと `git add`・`git commit` が、競合の印を残したままの取り込みのコミット(e3da77f・親 2 つ)になった。手元のコミットを `git reset --hard` で戻すことは許可されなかったので、印を外す直しのコミット(1223585)で前へ直した。merge は、出力を tail に通さず、1 回の呼び出しで回して終了の値と `git status` を見る。

**追補(2026-11-14・dcr):** merge を単独で回したのに、出力の「Automatic merge failed」を見ないまま、次の呼び出しで連絡文を書いて `git add` した。コミットは競合で断られたが、競合を解いた後の `git commit --no-edit` に、先に add した rep が入った(601c9f6)。merge の出力に failed があれば、ほかのファイルを add する前に、競合を解いて取り込みのコミットを単独で作る。

**追記(2026-11-16・coord):** 競合を解く道具(resolve_status.py)が assert で止まったのに、後ろの検査とコミットが `;` でつながっていて、競合の印の残ったファイルをコミットし main に反映した(決128 の status の行・すぐ直した)。漏れの検査は競合の印を見ない。解く道具と、印の有無の照らし(`! grep -rq '^<<<<<<< ' docs scripts`)を `&&` でつなぎ、通った時だけコミットに進む。status が open と closed に分かれた競合は、道具が扱えないので手で解く。
- 2026-11-17(kgb): 文書のコミットの && の後に git merge main をつないだ(3 回目・Already up to date で害なし)。コミットと取り込みは、別の呼び出しに分ける。

再発(2026-11-18・dcr): `git merge ... | tail -1; git diff --diff-filter=U; python3 - <<連絡文を書く>>` と 1 つの呼び出しにつないだ。取り込みが競合で止まったのに、連絡文を書き、git add まで進んだ(コミットは競合で止まった)。連絡文を退け、競合を解いて取り込みのコミットを単独で作り、連絡文を戻して `re:` も実物の名に直してからコミットした(88c6876 → 0ace38d)。
**How to apply(足し):** 取り込みの呼び出しは、merge と競合の確かめだけで終える。連絡文を書く呼び出しは、競合が 0 と見てから別に出す。

**再発(2026-11-19・dgr・36d7cf4 → feac5ae)**: `git merge --no-edit main 2>&1 | tail -1;` の後に `;` で rep の書き出しとコミットをつないだ。決161 の status の行(dgr の既読と kgb・acc の既読)が競合し、merge は止まったが、`;` の先で `git add` したファイルごと取り込みのコミットになり、競合の印が残った。直しは新しいコミットで 3 つの注記を 1 行にまとめた。
**How to apply(足し)**: dgr も、取り込みは `git merge --no-edit main` を単独の呼び出しで回し、出力の「CONFLICT」か `git diff --name-only --diff-filter=U` を見てから、次の呼び出しに進む。コミットの前に `git grep -l '^<<<<<<< '` が 0 であることも照らす。

足し(2026-11-20・dcr): 道具の直しをコミットする前に取り込みを回し、索引が競合した。直しは未ステージのまま取り込みのコミットに混ざらなかった(git commit はステージした物だけを入れる)が、危うい。取り込みの前に、直しをコミットするか、未コミットが 0 であることを確かめる。

**再発(2026-11-28・coord・bab51d4):** 取り込みの短い繰り返し(INDEX は ours・ほかは resolve_status2)の case に LOCKS.md を入れ忘れ、resolve_status2 が AssertionError で落ちたのに `git add docs/` と `git commit --no-edit` が進み、LOCKS の競合の印 3 行が main に入った。すぐ消して入れ直した(LOCKS は resolve_locks.py か手で 2 行とも残す)。**直し:** 取り込みの後、コミットの前に `grep -rl '^<<<<<<< ' docs/ scripts/ config/` が空である事を、&& でつないで確かめてからコミットする。case は INDEX・LOCKS・その他の 3 つを毎回書く。

**再発(2026-12-03・kgb・5eac4e61):** `git merge main` の出力を tail -1 だけで見て、同じ呼び出しで編集と索引の作り直しとコミットまで進めた。INDEX が競合していたので、そのコミットが取り込みのコミット(親 2 つ)になり、rep の直しが混ざった(印は 0 で害は無し)。**直し:** merge は単独の呼び出しにし、`git diff --name-only --diff-filter=U` を見てから次へ進む。tail -1 は「Automatic merge failed」を見落とす。

再発(2026-12-03 23:56・coord): dgr の取り込みを `; ` の後に dec の書き込みとコミットまで 1 回の呼び出しに並べ、INDEX の競合のまま決315 のコミットが取り込みのコミットになった(97894772・競合の印は 0・INDEX は作り直し済み・履歴は書き換えない)。取り込みは 1 回の呼び出しで終え、結果を見てから次を書く。

**再発 2(2026-12-04・kgb・673d26ea → 53e1d9d4):** 取り込みの後の処理(LOCKS の解放の書き換え・連絡文・コミット)を同じ呼び出しに続けた。LOCKS の競合を見落とし、印 3 行のまま取り込みのコミットになった。すぐ消して coord に知らせた。**決まり:** `git merge main` を回す呼び出しには、ほかに何も書かない。次の呼び出しで `git diff --name-only --diff-filter=U` が空である事を見てから進む。

再発(2026-12-05・dgr): 連絡文を書く呼び出しの頭で `git merge main ... | tail -1; git diff --name-only --diff-filter=U` を回し、索引の競合が出たまま同じ呼び出しで rep を書いて `git add` と `git commit` に進んだ。rep のコミットが取り込みのコミットになった(2e2b38bf・索引は作り直してから入れたので印は残らなかった)。競合の一覧が空でない時は、そこで止める。

- 2026-12-07(acc): 取り込みの直後に LOCKS を書き換える Python を同じ呼び出しで走らせ、競合の印の入った LOCKS を git add してコミットした(1f30eb1)。取り込みの結果の「競合」の行に LOCKS が出ていたのに、次の段へ進んだ。efb9981 で両方の行を残して直した。**取り込みの呼び出しは、競合が 0 の時だけ次へ進む(LOCKS の競合は、解いてから書き換える)**。

- 再発(2026-12-11・dcr・41d0150a → 6c60487a): merge を別の呼び出しで回したが、結果の「Automatic merge failed」を見ずに、次の呼び出しで LOCKS を書き直し、rep と一緒に git add してコミットした。取り込みのコミットに衝突の印 3 つが入った。merge の後は、diff --diff-filter=U が空である事を見てから、次の書き込みに進む。
- 再々発(2026-12-11 13:05・dcr): merge と書き出しを並べた呼び出しで送り、merge の失敗(INDEX.md)を見ずに本番の書き出しを走らせた。害は無かったが、merge の結果を見るまで次の呼び出しを出さない。

