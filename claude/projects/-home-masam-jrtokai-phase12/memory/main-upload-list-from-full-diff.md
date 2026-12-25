---
name: main-upload-list-from-full-diff
description: main に上げるファイルの一覧は、git diff main fed の全体から作る。照らしは main の版のファイルで(自分の木で照らさない)
metadata:
  type: feedback
---

2026-12-20 に、review_kit の図の資料の rep 2210 で「main に上げるファイル」を scripts/review_kit と文書だけで作った。fed の 12-14 のコミットが docs/review_samples/fedqab も替えていたのに、3 ファイルを漏らした。

その結果、main の束の作りの台本だけが新しい版になった。登録の記録は前の版のままで、test_rk_firstscreen が GENERATOR_SHA で落ちた。

さらに ckb に答えた時、登録の記録を fed の木で読み、「main を取り込む前の木による」と誤って答えた。ckb の照らしで、main の記録が前の版と分かった。

**Why:** 担当の枝は main より先に進んだコミットを持つ。一覧を範囲で絞ると、同じコミットが替えたほかの置き場を落とす。自分の木で照らすと、main の今の状態は分からない。

**How to apply:**
- main に上げる一覧は、`git diff --name-status main fed` の全体から作る。範囲で絞る時は、絞った外に何が残るかも書く。
- 「main ではどうか」を答える時は、`git show main:<path>` で main の版のファイルを読む。

関連: [[prod-version-check-mount-not-dec]]・[[hash-from-git-log-only]]。
