---
name: read-plan-gate-before-go
description: 正本への commit を頼む前に、その計画の門(人の承認の条件)を計画の本文で読む — 12-22 に計画 sha256 の承認を得ずに equip_layer の commit を頼み、dkb に止められた
metadata:
  type: feedback
---

2026-12-22 11:17、coord は S0-c 第 3 回の答えと ckb の「止めは無い」だけを見て、dkb に積荷 equip_layer の B の正本への commit を頼んだ(req 1117・needs_user_approval: no)。計画(docs/計画_決370_積荷equip_layer_dkb_20261220.md 改訂 5)の 6 行・153 行は「規則と型の id を固め、bkb が計画を作り直し、その計画の sha256 に人の承認が出た後」としていた。dkb が止めた(req 1119)。その後、利用者は名の型 3 案を入れて作り直すと決めた(追補 439)。

**Why:** 担当の 1 人の「止めは無い」は、その担当の持ち分の表についてだけの答えで、計画の門の全部ではない。会話の要約に「commit は第 3 回の後」とだけ残り、門の中身(sha256 の人の承認)が落ちていた。

**How to apply:** 正本・本番に書く段を頼む前に、計画の本文の commit の条件の行を grep で読み、人の承認が要る条件があれば、先に利用者に諮る(req の needs_user_approval も合わせる)。関連 [[read-dec-addenda-first]]・[[wait-for-named-condition-artifact]]
