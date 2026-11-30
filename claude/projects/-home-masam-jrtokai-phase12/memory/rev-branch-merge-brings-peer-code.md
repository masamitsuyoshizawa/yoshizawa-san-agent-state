---
name: rev-branch-merge-brings-peer-code
description: rev の枝を coord に merge すると、rev が確認のために取り込んだ担当の枝の未確認のコードが coord に入る(11-30 に bkb の 21 ファイルが入った)
metadata:
  type: feedback
---

2026-11-30 coord が rev の返事を代わりにコミットして `git merge rev` した所、rev が確認のために `Merge branches 'bkb' and 'coord' into rev` していたため、bkb の未確認のコード 21 ファイルが coord に入った。main と origin には上がらなかった(main への早送りの前の「文書以外の差 0」の照らしで止まった)。coord を origin/coord に戻し、文書だけを入れ直した(混ざった版は coord-contaminated-20261130 で残した)。

**Why:** rev と agy は確認のために担当の枝を自分の枝に取り込む事がある。その枝を merge すると、確認前のコードまで来る。

**How to apply:** rev・agy の返事は `git merge rev` しない。担当の枝と同じく、返事の連絡文(docs/comms/ の rev_to_coord・agy_to_coord と状態を直した依頼の便)だけを `git checkout rev -- <files>` で取る。main への早送りの前の「文書以外の差 0」の照らしは必ず残す。関連 [[merge-only-main-not-peer-branches]]。
