---
name: r709-23-accident-replace-dkb
description: 追補 700・709 中身が名と違う 23 事故の直し(dkb)。2027-01-01 05:31 に手元の正本へ書いた(今の B は 31dcd12489019e81)・V2 の一式の作り直しが次
metadata:
  type: project
---

**2027-01-01 05:31 に正本へ書き終えた(今の B は 31dcd12489019e81)。許しは使い切り。前後の控えは F: の v2/r709。残りは V2 の一式と索引の作り直し(手元だけ)。** 以下は書く前の記録。

2027-01-01 03:50 時点: rev と uix の 1 回目の点検は要是正 → 直して coord へ返した(便 20270101-0254)。2 回目の点検は、利用者の許しの後。 計画 v7(sha256 の頭 8c4624d6008e63e4)は、門・bkb の伏せ・ckb の照らしに合格。写しの演習と、落として戻す試しも合格。道具はコミット f1f06f7fa(計画と門の記録は 746fb87c6 の時のまま使える)。正本はまだ c2d0ed15fc9f278b(12-31 10:22 の版)で、書くと 31dcd12489019e81 に成る。

- 当日の台本は私有 r370/restore572_20261225/canon709: dumpcheck.sh before → write.sh commit fix → dumpcheck.sh after。戻しは back.sh(合図 back-fix が在る時だけ)。先に values.sh の DEC_fix と DAY を埋める。
- 書く時は --change-run・--change-run-dir・控えの記録 run/<回>.backup.json が要る。戻しは工程の --change-undo だけ(back.sh が呼ぶ。落ちたら同じ台本をもう 1 度)。unlock.py と backstate.py は使わない。
- 1 度だけの記録は、本体の木の accident_kb_v7/data/pipeline_state/replace_once/。消さない。1 度も確定していない時だけ、合図 again-fix と新しい回の名で書ける。
- graph_change_ingest.py と r700_*_gate などは触らない(触ると門の記録が使えなくなる)。写しの演習は r709/rehearse.sh。
- 工程の試し(rehearse)は、proto の設定が在る木(jrtokai-phase12-dkb)でしか G0 を通らない。新しい worktree には proto が無い。

**Why:** 利用者の許し(dec 20261231-1759)は、合格した計画 1 つを 1 回だけ書く事に限る。
**How to apply:** 書く前に、rev と uix の合格・coord の適用の便・main の LOCKS の予約・合図を確かめ、coord に 1 行知らせる。後の作業: V2 の一式の作り直し([[r705-v2-set-dkb]])と、14 件の設備の層・踏切の所属駅(次フェーズで実施予定)。
