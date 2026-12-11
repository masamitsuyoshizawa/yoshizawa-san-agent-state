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

**類推の試しの取り置き(決364 追補 270・12-11・rep 1247)**: 道具 reason_dkb/r364_analogy_holdouts_dkb.py・置き場 r364/analogy_holdouts_dkb/(目録 cb2edbdcc7b3efe8)。P-dev 15(c69f3807)・**P-lock 60(e93411ff・封印・dkb だけ・rkb に渡さない)**・P-harm 30(6b253315)。段 1 の群は outside 以外の 67 群を除いた・母集団 99(外れ・類例なし)。P-dev と P-harm は要れば代表の ID を私的に rkb へ。

**取り置き版 2(追補 271・12-11 13:08・rep 1308)**: 版 1 は使わない。道具 reason_dkb/r364_analogy_holdouts_r2_dkb.py・置き場 r364/analogy_holdouts_dkb_r2/(目録 c26d3b0c381fb569)= P-dev 13(I' 6・II' 7・4e82d46d)・**P-lock 60(9ce7f3a5・封印)**・P-harm 30(70e96ba7)・rkb に渡すのは P-dev_for_rkb.jsonl(unit・字・層だけ・97e16497)。概念の当て = accident_kb_v7/scripts/cause_concepts.py の derive(B の Equipment の名の全部で)。**採点器の段 a1 は rkb の門 v6 の口が決まってから実装**。

**段 a1 の口と候補の形(rkb・会話 12-11 13:2x・未コミット)**: 門 v6 = add a1_manifest(P-dev_for_rkb.jsonl の sha16)・枠 scoring・段 a1・役割 dev・manifest_path・単位 score:〈unit16〉|〈鍵16〉(A1_SCORE_UNIT_RE)・stage_cap a1 65。候補 = rkb の a1_candidates.jsonl(1 行目 目録 r364-a1-candidates/1・行 = unit・arrangement〔C2・P1・P2・P3〕・top5〔rank・text・layer〕・seq・reply_sha16)・**C1 は dkb が作る**(下地 9be9072e)・本物の照らし = rkb の r2 の rebuild を回し直して同じ bytes・鍵は段 t3 と同じ(正解と候補の字の sha16)・layer は判定器に渡さない。**rkb の門 v6 の版と rebuild の関数の名と道が来てから実装**。

**採点器の段 a1(12-11 13:37・rep 1337・rev 待ち)**: 枝 dkb-r364a1 0b8bdbe50・**score_tool 63220f92af4b13f2**(段 a1 の印は score_tool を台帳から引き継ぐ = dec に change: score_tool 9ff928ab -> 63220f92 が要る)。口 a1-score・a1-tally(承認 → 指示の文 → score_tool 自己照らし → P-dev 対応 → rkb の r2_analogy.rebuild_text で回し直し → 判定器 → 正解 → 仕事 C1〜P3 → t3_links を段 a1 で → 呼ぶ)。試験 a1 15/15・t3 69/69・T2 62/62(rkb d9251f8d6 の門 v6)。rkb へ引き金の信号 trigger_signals_for_rkb.jsonl(053894be)。main へは rkb の門 v6 と一緒に。

**rev 1343 の直し(12-11 14:02・rep 1402)**: 段 a1 の score_tool は **2e3ba671f5bcbcfe(dkb-r364a1 635ae14a8)**・63220f92 は使わない。confirm は照らしたバイト列を返し、採点と数えはその列だけを解く(道を読み直さない)。試験 a1 18/18。dec の行は change: score_tool 9ff928ab -> 2e3ba671(rkb に知らせた)。

**段 1a の採点(12-11 16:23・rep 1623)**: 判定器 51 回(上限 65)・台帳 369/400・残り 31。P-dev 13 で当たり C2 3・P1 2・P2 3・**P3 4**(correct C2 1・P3 1)・C1 は保留 11 で比べに使えない。C2 との対 = P3 は hit で改善 2・劣化 1 / correct で 1・1。選びの数え方(hit か correct か)は coord の決め待ち。記録 r364/a1_dkb(tally acdf1fd9)。

**本試しへ(12-11・利用者の決め = 案 3・P-lock 60・対照 C2・P-harm 30)**: rkb が計画。dkb の案(req 1625)= P-lock の入力は計画の承認の後に dkb が作り sha16 だけ dec へ・生成は rkb の r2_analogy を dkb が回す(rkb は数だけ)・並び C2 と P3・主の軸 hit で改善 − 劣化 ≥ +9 かつ片側 McNemar p<0.05・Harm-1 = 0・回数 生成 60・採点 120 まで(台帳の残り 31 = 上限の引き上げが要る)。**P-lock は計画の承認まで開かない**。

**本試しの計画 段1b(rkb 改訂 1 eb06931a)**: 段は a1 のまま目録を change。dkb の直し = 突き合わせを今の目録の問いの指紋で絞る(unit_heads)・層 H の Harm-1(枝 dkb-r364a1 1d018c498・score_tool 2ad82b1e077a73e8・a1 22/22・変異 4/4・rep 1631)。承認の後に dkb が P-lock の入力を作り P-dev との重なり 0 を数で出す。rev と main は門 v7 と一緒の見込み。

**段 1b 計画 改訂 3(d251ca2b)の 4 点(12-11 16:46・rep 1646)**: 採点器 bcd51c01b・score_tool 3afd570eb5a7a223(枝 dkb-r364a1・main 未)= 承認の印の a1b_plan で段 1b・頭の plans [p2,p3]・行 C2/P2/P3・採点 C2/P3・欠けの倒し(P3 外れ・C2 当たり・H 悪化)・McNemar 片側・Halluc-out は判じない。**P-harm の固め a1b_harm df8ded194bbd36ae**(r364/a1b_dkb/P-harm_fixed.jsonl・n 30・h 1・比べられる 1)。指令 a1b-harm。試験 32/32・変異 7/7。

**rev 1749 の採点器の側(12-11 18:57・rep 1857)**: f5e46d804・score_tool bff0f1a096fdc7d9(枝 dkb-r364a1)= score_a1b(予備で 1 度・closed = close_unretried・failed・unreserved)・a1b_links(台帳と 1 対 1・枠の尽きは今も尽きている時だけ)・Halluc-out = A.halluc_out で線に。試験 a1b 45/45(門の写し)・変異 9/9。**門 v7 f3f9fbfc は判定器の予備を READER_UNKNOWN で拒む(589 行・元の枠を見ない)= rkb に直しを頼んだ**。試験の門は R364_REASON_DIR を rkb の版に(rkb の試験の模を import すると試験が走り終わるので写す)。

**段 1b の入力(12-11 19:28・coord 案 A = 入力を作るのは「開く」でない)**: r364/a1b_dkb/P-lock_for_rkb.jsonl sha16 12f124e0319c4610(61 行 = I' 3・II' 57・H 1・P-dev と重なり 0)・対応の表 P-lock_map.jsonl 969581b5(採点器の --pdev)・道具 reason_dkb/r364_a1b_plock_input_dkb.py。**承認の印の dec の後まで生成も採点もしない**。採点は a1-score に --a1-manifest その道・--pdev その対応の表・--harm P-harm_fixed。

**段 1b の結果(12-11 19:52・rep 1952・追補 279)= 不合格**: P-lock 60 で改善 10・劣化 3・純増 +7(線 +9)・p 0.046・Harm-1 0・Halluc-out 0。当たり P3 21・C2 14(correct 5・2)・Tag-II' に寄る。生成 122 + 予備 1(形の外れ 1 は 2 度目の run で回復)・並べ直し same 23a20224・採点 122・台帳 614/625。置き場 r364/a1b_dkb(analogy・score)。線は回した後に替えない = 確定。

**段 2(追補 281・rkb 計画 改訂 1 623c4b51)**: 残り 319 群 = 当たり 191・外れ 128(I' 17・II' 111)・**外れで類例なし 26**(段 1 の P-lock の母集団)= 計画の発火 115〜180 に届かない → 母集団は利用者の決め待ち(rkb 推し = 外れ 128 全部)。取り分けと封じは決めの後・段 T の写しは rev の後(信号 7 つを足す: n_strong・n_questions・uncertainty の数・1 位と 2 位の差・上位 5 の点の和・系統の数・B の p の最大)。採点のトークンの記録を足した(dkb-r364a1 7cf9e7505・score_tool 4b8e8a68602602d0)。段 1b の生成 usage = 入力 63,425・出力 61,339(123 回)。

**段 2 の決め(12-11 夜・利用者 (c))**: 段 2 の測りは全件追加の後。今は rkb の段 T(LLM 0)だけ = dkb は rev の後に段 T の写しを作る。新しい取り置きは全件追加が B に入った後(段 T の当たりの写しの群は除く)。

**段 T の写し(12-11 20:05・rep 2005)**: a1b_dkb/trigger_design_for_rkb.jsonl sha16 72ce2378bfc76fe6(163 行 = dev 13・lock 60・harm 30・hit_extra 60・種 r364-stepT-hit-extra-v1)・対応の表 trigger_design_map.jsonl c742bf8a。信号は plrh_b0 から・段 1a の 43 行を再現(n_candidates = 応答の候補の数・p の和は 6 桁で丸め)。道具 reason_dkb/r364_stepT_design_copy_dkb.py。**全件追加の後の取り置きはこの 163 群を除く**。
