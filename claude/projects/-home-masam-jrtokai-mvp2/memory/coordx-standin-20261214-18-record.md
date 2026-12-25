---
name: coordx-standin-20261214-18-record
description: coordx の代役(2026-12-14〜12-18 08:23)の要点・決414〜434・東京 v2.8.1・手元 8741〜8747・次の提案は 43 行の再採点
metadata:
  type: project
---

coordx が代役の間(2026-12-14 14:34〜12-18 08:23)に決414〜434 を出した。12-18 に coord が 2a3584b8 まで ff で取り込んだ(漏れの検査の当たりは一般の文末 12 字を除く 8 字に足した)。

- 決414: 当面は Codex(coordx・rev)が実務、Claude Code は照会だけ。図面は保留。
- 東京は v2.8.1(0f9192b1・決432・439 本・新幹線 292 本を含む)。復旧は /home/ubuntu/demo432/rollback.sh。次のクラウドの変更は別途判断。
- 手元 8741(v2.5.1)〜8747(v2.8.1)が tmux で待ち受け。手順は COORD_STATE §9〜§22。
- 決433・434: 質問集 203 行を国内 Bedrock で暫定評価(期待回答の無い行を含む)。結果は docs/検討記録/20261217_coordx_qa433.md と data/private/meeting/。次の提案は、ほかの方式で 〇・KB で × の 43 行を同じ基準で再採点。

**Why:** 戻った後に版と決めの流れを追えるようにする。
**How to apply:** 詳細は docs/COORD_STATE.md §7〜§24 を正本とする。関連: [[coordx-standin-update-coord-state]]・[[demo-changelog-every-change]]。
