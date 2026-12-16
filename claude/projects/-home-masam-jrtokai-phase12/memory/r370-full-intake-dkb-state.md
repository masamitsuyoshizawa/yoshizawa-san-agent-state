---
name: r370-full-intake-dkb-state
description: 決370 全件追加の dkb の状態(12-12 0 時の区切り)= a4_prepared の束の承認の演習 4 回目まで済み・次は TWIN_CANDIDATE の印の段と A5/P1P2 の通し
metadata:
  type: project
---
**区切り 2026-12-12 00:1x(coord の指示で /clear 前に書いた)**

済み:
- 持ち分(coord の決め): 積荷(取り込み・採番・ingest_pipeline の入力)= bkb / 写しの演習・B 正本と D-KG への commit・P1・P2 = dkb。正本への commit の前に利用者に諮る。
- a4_prepared(bkb・main 5242a24db)= 出来合いの stage1 を LLM 0 で B へ。G4・G6・G8 は deferred_to_close に送る。G3_BUNDLE は束の承認 1 回で件を縦に(中身の sha と new_shared_nodes で照らす・作り直し 3 回まで)。G2 は氏名の候補 0 で自動。
- 演習(b001 の 20 件・積荷 private r370/a4/payload_b001_v3_20261211・manifest 6d5f057828f4b112・--prepared-unit は bulk-20261106__〈仮 ID〉)= 4 回目で 20/20 完了・件ごとの人の承認 0・束の承認 3 回(G3_SPAN・G3_BUNDLE・CLOSE_G6_G8)・455 秒・LLM 0(sitecustomize の包み scratchpad/llmguard)・正本不変。rep 20261212-0012 系(rehearsal-4)。
- dkb の道具(枝 dkb・main ではない物あり): rehearse_a4_batch_dkb.py(束の承認の演習の台本・--tree に bkb/main の木)・close_vocab_dict_dkb.py(締め・見送りだけ・試験 3/3)・twin_strata_dkb.py(双子の層・main 13466a417)・rehearse_env の a4_prepared の口(枝 dkb-a4h 18fb1f318・rev 未)。
- 双子: 層の代表で閉じる(coord 決め)。印は束ごと・DUPLICATE_OF は全件の後に利用者の承認で 1 度。P1・P2 は候補も除き、除かない数も並べる。今の B 699 で候補 154・既知の双子 98 は全部候補に入る。
- ID(決367 追補 265 = 案 A): 内部の id は acc:NNNN のまま・新しい件は acc:0701〜・accr_id を加法。評価は acc:NNNN。
- 演習の写し(20 件入り)の容器 neo4j-rehearse-b / -dkg を残している(接続 private rehearse_conn_20261211-2124.json)= A5 の残りと P1・P2 の通しに使う。

**12-13 04:39 追記**: TWIN_CANDIDATE の段を作った = mark_twin_candidates_dkb.py(枝 dkb dc8cd7c5b・sha16 e4b823f22b95b6ca = dc8cd7c5b の版)・試験 7/7・写しで 1 本・冪等・rev 待ち(rep 0439)。neo4j のドライバは /home/masam/jrtokai-phase12/venv/bin/python にだけ在る。coord の決め(12-13): P1・P2 は写しの全件後と正本の全件後の 2 度・1 度は 12-03 で約 13 分・全件後は 30 分〜2 時間(推定・rep d561d5276)。bkb の積荷の道具ができたら束ごとに工程を止まる所まで回す。

**12-14 09:30 追記**: 写し neo4j-r370-copy-b/-dkg(18707/18708)・C 18709・語彙 18710・作業の記録 private r370/copy_run_20261213/work.json・工程の状態は /tmp/rehearse_ks93i9cr(再起動で消える)。b001 は写しに入った(acc:0701〜0720)・P2 = 正答(5) 213/566(rep 20261213-2115)。14 束は span 済み・書き込みの段を 1 本の直列で 12-14 09:2x に開始(run_a4_parallel_dkb.py --stage write・約 25 時間)。並べは rev 2143 要是正(工程の全体の錠)で止めた。coord の決め: 書き込みの後に prepared_payload.py(main 5e86e4b5d)だけ一時ツリーへ写し前後の sha を記録して 20261207 の 5 束を回す・P1・P2 の rep に版の表。正本は写しの全件の P1・P2 の後に案 B(載せ替え)を利用者に諮る(rep 20261213-2137)。

**12-15 00:27 追記(決370 追補 345)**: b001〜b004 は写しで閉じた(b004 は前の方式の回し手・end.json 全長 5ecb5f51…547c が例外)。b005 は書き込み 499 済み・事前の測り済み(4 鍵は rep 20261215-0012)。**常駐の制御 r370_autorun_dkb.py(dkb c0b7ca247・私有 copy_run_20261213/autorun_bin/ の写しで pid 2573869)が b005 の end → b006〜b014・bL01 を自動で回している**。計画 autorun_plan_20261215.json(c9a7fd1d826433fe)。見張り = 同じ置き場の autorun_state.json・autorun_log.jsonl。止め = STOP_AUTORUN。回し手は ../jrtokai-phase12-dkb-b004end(5d23217d2)・工程は一時ツリーに bkb 5fd0aff4e の版。LOCKS は全期間 open(済んだら解いて rep)。b015〜b018・bL02(20261207)はこの後に別の判断。

次の一手:
1. (済み 12-13)TWIN_CANDIDATE の段。
2. 残した写しで A5 の残り(概念の写し・頻度)と P1・P2 の通し(問いは 566・612 固定・知識だけ増やす・判定器は Bedrock Sonnet + AIP)。
3. 締めで「採る」の適用の段(今は DECISION_NOT_SUPPORTED)。
4. 本番の A4 の束が止まる所まで済んだら、bkb と最初の実の回を組む。
5. 双子の層の 2 段目 = 束ごとの印の積荷と review_kit の合成の束(agy の点検)。
待っている相手: bkb(本番の A4 の束)・coord。
ほかの待ち: 決370 場所の台帳(bkb の最終完成版の計画)・C の施設の層(ckb の L1 の実装の後に S1〜S3)・決364 段 2 は全件追加の後。
