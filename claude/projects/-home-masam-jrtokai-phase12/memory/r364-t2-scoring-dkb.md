---
name: r364-t2-scoring-dkb
description: 決364 T2 の採点(dkb)の状態 — 道具は枝 dkb-r364t2 0c6bb8703(rev 1855・1953 の是正の版)・分母は t2_dkb_r179 の版を使う・採点は rev 合格と coord の合図の後
metadata:
  node_type: memory
  type: project
  originSessionId: a8683e03-1306-4a31-bc43-3323a207949a
  modified: 2026-12-01T10:05:08.771Z
---

決364 推論 KB の T2 の採点は dkb の持ち分(決364 追補 169・170・175・178・179・2026-12-01)。

- 計画 docs/計画_決364_T2の採点_dkb_20261201.md 改訂 0(承認 追補 175)。道具 knowledge_kb_v8/scripts/reason_dkb/r364_t2_score_dkb.py(枝 dkb-r364t2・0c6bb8703 = rev 1953 の是正の版・その前 a8f845c39・28ee41fc2)。
- 判定器の台本 judge_loo700.py は変えない(版の指紋 judge_harness_sha は関数の字から作られる = 切り出すと基準 jv2_20261026 と同じと言えなくなる)。judge() に「門を通す呼び口」を渡す。
- 台帳は rkb の門 r1_call_gate.py(kind score・role dev・stage t2・52 で打ち切り・判定器は予備を使わない = 形の外れで止めて coord へ)。
- 時点を証せる決まりは追補 179 で「行 0 の時刻が読めれば証せる・場所は問わない」に替わった(追補 175 の「場所も行 0 に」では (c) 0)。**報告に「当時の入力 = 行 0 の時刻まで。場所を含まない事がある(13 のうち場所が行 0 に全部在るのは 1)」を必ず添える。**
- 分母(追補 179 の版): (a) 7・(b) 7・(c) 7・時点を証せる 13。**採点と tally は --out-dir knowledge_kb_v8/data/private/r364/t2_dkb_r179 で回す**(tally はその置き場の denominators.json を読む。t2_dkb/ は追補 178 の古い決まりの版)。
- 回す時の環境: R364_REASON_DIR = rkb の作業ツリーの reason(案 2・追補 178)・DKB_MAIN_TREE=/home/masam/jrtokai-phase12・採点は R364_T2_SCORE_GO=1 と AIP の環境の source(r369/aip_env_tokyo_20261201.sh)。B を読む時は LOCKS と予告。
- 報告に書く事: Strict@3 と @5 は同じ数(L3 v2 で決まる厳密は 1〜3 位だけ)・下げの害は「測っていない」・「厳密は判定不能 n 件」。最終の代表 14 は読まない。

**Why:** 置き場を 2 つ作った(決まりの替えの前後)ので、古い方で数えると (c) と共通の代表を誤る。
**How to apply:** 採点の合図が来たら、まず rev の合格の版と 0c6bb8703 が同じかを照らし、t2_dkb_r179 で回す。関連 [[why-reasoning-kb-r364]] [[rkb-stage1-design-state]]

**結果(2026-12-01 20:31・追補 186・rep 20261201-2032)**: 判定器 33 回(全部 done・未完 0)・台帳 195/400・枠 scoring 33/108。G2 = §15-7 の 4 行目「見込みが無い」(害として報告)= 比べられる 11・差 −2(S1 3 対 下地だけ 5)・共通 8(S1 2・S0 2)・高 0。主の数 S0 2/8・S1 3/11・S2 3/12・下地だけ 5/13・Strict 0・拾い直し(7 問)S1 1・S0 0・害 3。記録は t2_dkb_r179/ の judgments_t2.jsonl(788344ae1399776a)と tally_t2.json(d0d0286958e74c2e)。

**A 案(追補 189・190・12-01 夜)**: T3 は回さない。負けた理由の採点の側の節 = docs/報告_決364_T2_下地に負けた理由_採点の側_dkb_20261201.md(集計だけ)。**問いごとの表 per_question_dkb.json(d77cf5d217bc5b3c)は rkb に渡さない**(開発用の 13 を作り直しの評価にもう 1 度使うため・紙 §13-3)。拾い直しの 5 問を判定器で 6 位より下まで見る件(11〜22 回)は、作り直しを諮る時に一緒に諮る(今は呼ばない)。

**最終の 14(追補 196・rev 2119・12-01 21:49)**: 作り直しの評価の最終の 14 は **dkb だけ**が束 B(最終専用・本文 sha256 06a80eeb…8461・目録 a6d99550…ca11)を開き、読み・予想・採点・集計まで行う。rkb には集計だけ。手順と固める物 = docs/節_決364_最終14の評価の手順_dkb_20261201.md 改訂 0(3206d9964423b751・rkb の計画 改訂 2 に入る)。最終の成員の指紋 66b9c7901637f6c5・下地の数 9be9072e452b2553・門の段 t3(読み 56・採点 56)・最終の 14 の目録 = knowledge_kb_v8/data/private/r364/t3_dkb/final14_manifest_v1.json(sha256 cfb1d285…5660・dec の add: に道と指紋だけ・rkb は ID を持たない)。**開く前に**: 採点の道具を final・t3 に広げて rev・rkb の門の t3 版・coord の合図。成績を見た後に版を替えたら同じ 14 を独立の評価に使わない。エ(作る側の事故を足す)は v2 の後(追補 194)。

**採点器の段 t3 版(coord req 20261205-1510・rep 20261205-1524)**: 枝 dkb-r364t3 765bc8baa = score_tool r364_t2_score_dkb.py sha16 389497d8e52518a1(口 t3-denominators・t3-score・t3-tally・final_preopen → 予想の道具の回し直しで引き渡しが same → role final・stage t3)。最終の目録は **版 2 final14_manifest_v2.json sha16 beeca2a3e9c0bd6f**(版 1 は schema の名が門の r364-final-manifest/1 と違い拒まれる形だった・代表は同じ)。試験は rkb の試験の部品(tests/syn.py・test_r1_read・test_r1_final_freeze)を使う = rkb が直すと壊れうる。次 = rev → 承認の印の dec(add: final_manifest・score_tool)→ rkb の改め → 読み 56 → 予想 → 分母 → 採点 → 数え。

**rev 1539 の要是正の直し(12-05 15:45・rep 1545)**: score_tool は **e2ca7e8812058022(dkb-r364t3 5636a2a3d)** に替わった(389497d8 は使わない)。採点の口は承認 → 指示の文 → 回し直し → 判定器 → 正解の順・数えは記録の行に返事の原文を残し台帳と 1 対 1(t3_links)・代表 14 は FINAL_REPS。試験 t3 62/62・変異 25/25。採点の単位に素の事故 ID が入る問題は coord の決め待ち(案 A = 門で指紋に・推し / 案 B = 台帳を dkb だけが持つ)。

**案 A(12-05 16:02・rep 1602)**: score_tool **941237e91d52796b**(b56ac18e4・試験 873805252)= 段 t3 の採点の単位は rkb の門の score_unit(score:sha16|鍵・rkb 331d4a955 の r1_call_gate 950068c32588d2b9)。実の門で t3 65/65・T2 62/62・変異 28/28。sha16 は総当たりで戻せるが、群の一覧に役割 final が在り rkb の道具は最終の代表を自分で求める = 鍵つきの指紋は要らないと答えた。次 = coord が rkb の分と 1 便で rev。

**rev 1619 の直し(12-05 16:23・rep 1623)**: score_tool **9ff928ab926573f0**(dkb-r364t3 604842c70)= 指示の文の照らしを t3_preopen に入れ 3 つの口とも開く前に・数えは t3_links が返した行だけ。実の門 331d4a955 で t3 69/69・T2 62/62・変異 30/30。rev の往復は次が 3 回目で最後。

**rev 1631 合格・利用者が最終の 14 を承認(12-05 16:3x・dec 1642)**: 段取り (2) = 採点器を main へ早送り済み(main d320e8672・score_tool 9ff928ab926573f0・門 950068c32588d2b9・rep 1644)。次 = rkb の値の取り直し → coord の承認の印の dec → rkb の台帳の改め → 合図 → dkb が 1 度だけ(読み 56・予想・分母・採点 56 まで・数え)。回す前に LOCKS と予告(束 B・B の正本の読み)・AIP の env を source。

**最終の 14 の結果(12-05 17:09・rep 1709・決364 追補 266)**: 1 度だけ回した = §15-7 の 4 行目「見込みが無い」(害)。比べられる 7・差 −2(S1 2 対 下地 4)・高 0・共通 4(S1 2・S0 2)・主 (b) 11 で S1 1・S0 1・害 1。LLM 84(読み 56・採点 28)・台帳 279/400。記録は r364/t3_dkb(tally f2da133bf58e8173)と r364/t3_dkb_reads。**最終の 14 はもう独立の評価に使わない**。
