---
name: r709-23-accident-replace-dkb
description: 追補 700・709 中身が名と違う 23 事故の直し(dkb・2027-01-01 02:02)。計画 v7・写しの演習・当日の台本は合格・rev と uix の点検と coord の合図を待つ・正本へは 1 回だけ
metadata:
  type: project
---

2027-01-01 02:02 時点: 計画 v7(sha256 の頭 8c4624d6008e63e4)は、門・bkb の伏せ・ckb の照らしに合格。写しの演習と、落として戻す試しも合格。道具はコミット 746fb87c6。正本はまだ c2d0ed15fc9f278b(12-31 10:22 の版)で、書くと 31dcd12489019e81 に成る。

- 当日の台本は私有 r370/restore572_20261225/canon709: dumpcheck.sh before → write.sh commit fix → dumpcheck.sh after。戻しは back.sh(合図 back-fix が在る時だけ)。先に values.sh の DEC_fix と DAY を埋める。
- 工程が落ちると錠(.pipeline.lock と stem の .lock)が残り、--resume が止まる。unlock.py が、持ち主が居ない事を見て脇へ移す。
- 工程の試し(rehearse)は、proto の設定が在る木(jrtokai-phase12-dkb)でしか G0 を通らない。新しい worktree には proto が無い。

**Why:** 利用者の許し(dec 20261231-1759)は、合格した計画 1 つを 1 回だけ書く事に限る。
**How to apply:** 書く前に、rev と uix の合格・coord の適用の便・main の LOCKS の予約・合図を確かめ、coord に 1 行知らせる。後の作業: V2 の一式の作り直し([[r705-v2-set-dkb]])と、14 件の設備の層・踏切の所属駅(次フェーズで実施予定)。
