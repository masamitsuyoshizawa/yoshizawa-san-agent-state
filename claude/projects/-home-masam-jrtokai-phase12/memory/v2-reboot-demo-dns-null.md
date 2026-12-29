---
name: v2-reboot-demo-dns-null
description: V2 の台が起き直すと dockerd が箱の Dns を null から [] に替え、点検済みの demo_r655.py の姿の比べが外れる(12-29・台で確定)・直しの版 59a2431cf は点検待ち
metadata:
  type: project
---

2026-12-29 00:00 から V2 の台が年末の自動停止で止まった(再開の予定 2027-01-04)。台(dind)で「甲の公開中に止まり、起き直した」姿を作って確かめた。

- 起き直した dockerd は HostConfig.Dns を null から [] に替える。8e44474ac(点検済み)と甲の demo_r655.py は、戻しの終わりの照らしで rc 5、次の公開の新しい箱の照らしで rc 3 になる。
- 点検済みの物だけで出来るのは、試しを閉じるところまで(甲の demo rollback rc 5 → go rollback rc 0 → IMDS の apply)。
- 直しの版は枝 fed-r682b 59a2431cf(8e44474ac から 4 ファイル・空の並びと null を同じと見る・demo_close_r682.py と reboot_read_r682.py)。台は起き直し 47/47・無し 65/65。点検は利用者の許しの後(682 の 3 回は使い終えた)。
- IMDS の守り(追補 591)は、nginx が internal でない試しの網につながっていると前提 P5 で置かれない。起き直した後は go rollback の後に apply が要る。
- aa365-reader は start_reader.py が推論プロファイルを「ちょうど 1 つ」で取るので起きない。
- 便は 20261229-0812(fed→coord)。

**Why:** 点検済みの道具でも、台の起き直しを経た姿は試していなかった。
**How to apply:** V2 の箱の姿を比べる道具は、台を起こし直した後の姿でも台で通す。[[r655-registration-trial-fed]]
