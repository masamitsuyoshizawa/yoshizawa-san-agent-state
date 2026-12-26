---
name: r619-position-write-path-dkb
description: 決370 追補 619 事故の位置の節を手元の B に足す道(dkb)の状態と、次に V2 の一式を作る時の注意
metadata:
  type: project
---

- **12-26 12:55 に手元の正本へ書いた。今の B は 75c5a0dbd4c121d9**(節 255,095・結び 484,031)。計画の版 3(sha16 278744bcf28bf38d)・rev と uix 合格・控えは前 20261226-1251 と後 20261226-1257・外す計画は rkb の plan619_v3/plan_remove.json。V2 へは渡さない。追補 623 で手元の準備だけ許し: 一式 = r370/bswap_pos619_NOT_FOR_V2（表に notice の欄・許しが出たら断りの無い表を作り直す・B_DIGEST は替わらず ac8ca3f8）。
- 道具は枝 dkb b2a8bc875(graph-change-position/1・門 r619_position_gate_dkb.py)。台本は私有 r370/restore572_20261225/pos619/(env.sh・copy_trial.sh・neg.sh・dumpcheck.sh・commit.sh)。
- 許しは手元の正本だけ。V2・画面・口・AI に見せる事は含まない。

**Why:** 正本に書いた後に、正本から V2 の一式を作ると、位置の節も一緒に V2 へ出る。
**How to apply:** 次の V2 の一式を作る前に、位置を載せる許しが在るかを coord に確かめる。場所の結びか名を替える時は、位置の作り直しが要るかを便に書く。関連: [[r599-place-restore-plan-dkb]]・[[r603-position-link-rkb]]
- 12-26 午後(追補 623): V2 に載せる許しが出て照らしの表を作り直す時は、notice を外し、位置の 12 欄(Position の unit_id・shape・tier・tier_reason・ledger_version・run_id・distance_class・scale・lat・lon・error_m と FacilityRef.id)を足す = rkb と合意・fed も 12 欄とも数えられる事を確かめた(枝 fed ed34cc0f7)。数は便 20261226-1512。索引の版(bkb-gd-5)は位置の 6 種類を外した値 1662dda08d664b75 と比べる。
