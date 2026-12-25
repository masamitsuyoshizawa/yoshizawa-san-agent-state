---
name: detached-worktree-missing-kgapi-data-links
description: 担当の枝を一時の木(worktree --detach)で回す時は、その担当の木の git 外のリンク(knowledge_kb_v8/data の dict・dkb・eval と kg_api/data・kg_api/kb/data・kg_api/kb/index)を全部そろえる。無いと D-KG の診断が黙って別の答えを返す
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9a237605-0d32-4e51-830d-0103b0cb8ee4
  modified: 2026-12-21T09:48:22.364Z
---

2026-12-21 に ckb が dkb rep 1753 の測り(LOO 646 問の D-KG の診断)を再現した。1 回目は、一時の木に kg_api の 3 つのリンクが無かった。

- 診断はエラーを出さずに動いた。
- 646 問のうち 314 問で上位 5 の並びが替わり、162 問で C の状態が違った。
- 当たりは概念@5 30・系統@5 82 で、dkb の 36・125 と違った。
- 保存値の指紋(stored_sha16)は同じだったので、それでは気づけなかった。
- リンクを足して回し直すと、応答の記録は字まで同じになった。

**Why:** dkb の木は、git 外のデータを本体ツリーへのリンクで持つ。`ls -la` で見れば分かるが、git worktree add では作られない。

**How to apply:**
- 担当の枝の道具を別の木で回す前に、その担当の木で `git status --short --ignored` と `ls -la` を取り、リンクを全部写す。
- 再現は、指紋や数だけでなく、応答の記録の字(sha256)で照らす。
- 関連: [[merge-only-main-not-peer-branches]]、[[r370-p2-stage2-ckb]]
