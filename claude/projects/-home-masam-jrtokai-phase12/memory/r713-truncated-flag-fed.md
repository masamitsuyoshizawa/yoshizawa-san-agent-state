---
name: r713-truncated-flag-fed
description: 追補 713-B・714 KG API の切れた印と時間の上限(fed・2027-01-01)— 713-B 15a16c144・714 4ba2daf1b・713 改 3 6b0ed6f9f・714 改 2 f1cb1e5fc・ckb 合格・2 回目の点検待ち・V2 は未
metadata:
  type: project
---

- 直し: 見せる照会は LIMIT 100 のまま、DB へだけ LIMIT 101(枝 fed 7e740bb19)。3 つの版 = main kg_api/app.py・V2 の今(追補 569 の版 d64fe038)に当てた r713_truncated/live_r569/app.py・r700 の部品(追補 623 の版 9eebbd54)に当てた r713_truncated/r700_r623p/app.py(bd3d9c37)。試し test_r713.py 109/109(使い捨ての neo4j・取引の上限 2s・fastapi は ~/jrtokai-phase12/venv)。
- coord の決め(1-1): 誤りの言葉の数が 101 に替わるのはそのまま。timeout_ms が効いていない件(s.run の timeout は照会の引数と読まれる・手元 6.1.0)は利用者に諮り中 — **答えまで直しに入らない**。rev・uix の点検は 1 回ずつで、その答えの後にまとめて coord が頼む。
- r700 へは値の作り直しの時に position_parts の app.py を bd3d9c37 に替える(live_sha256 d64fe038 は替えない)。

**Why:** 点検の許しが 1 回ずつしか無いので、版を動かすと点検をやり直せない。
**How to apply:** ckb の返し(*_ckb_to_fed*rep_r713*)を受けたら直しの要否だけ見る。時間の上限は coord の dec を待つ。関連 [[r700-e5-cert-and-v2-reflection-fed]]

- 2027-01-01 15:11 の決め(20270101-1511): 1 行多く引く形は取り下げ。行は LIMIT 100 のまま返し、ちょうど上限の数の時だけ 2 度目(LIMIT 101)で印を決める。2 度目が誤り・時間切れなら印は真。2 度目の上限は残りと 3 秒の短い方。2 度目の誤りは返しに出さない。UNION の後ろだけに掛かる形は限りとして書く。
- 追補 714(利用者の許し 1-1): 時間の上限を Query(…, timeout=) で効かせる。順 = 測り → 両方の直し(713 の上に別のコミット)→ ckb の壊し試し → coord が rev・uix。B の測りは超え 0(最長 2.6 秒・103 照会)。C は ckb に頼んだ(measure_ask_r714.py・11c76f462)。**C で上限を超える物が 1 つでも在れば直さず coord へ。**

- 2027-01-01 15:48 現在: 713-B 改 2 = 枝 fed 15a16c144(test_r713 130/130)、714 = 4ba2daf1b(外の照会 4 か所と切り口別検索だけ Query の timeout・run_read の 6 番目 enforce・2 回目の引きの誤りは warnings に「追加照会の実行失敗」・test_r714 53/53)。rep 20270101-1548_fed_to_coord_rep_r714-timeout-done・ckb へ壊し試しの req 20270101-1548。r700 へは app.py を r714_timeout/r700_r623p(c67135e919c71777)に、facet_router は r714_timeout/live_facet_r483(53e793ec)を新しく差す(r700 の部品に無い)。
- **次:** ckb の返しを見て、直しが要れば 3 つの版とも patch で当て直す(手で直さない)。その後 coord が rev・uix の点検を 1 回。
- 16:0x: ckb の壊し試し(20270101-1601)は合格。coord の決め 1602 で「外の照会は timeout_ms 0 以下でも既定の 30 秒」を 714 改 = 7e42342ce(patch_r714z.py・出力 r714_timeout/zero_default/)に積んだ。ckb にその差だけを直に頼んだ。合格したら rev・uix 向けの便を 1 通にまとめて coord へ(名 *_fed_to_coord*r713-r714-review-pack*・範囲は 01b142b36 の版からの差・出す前に指紋と現物を照らす)。r700 へ載せる app.py は zero_default/r700_r623p(d80ea2f5cb249841)に替わった。
- 16:20: ckb は 714 改も合格(20270101-1619)。点検の一式の便 20270101-1620_fed_to_coord_rep_r713-r714-review-pack(枝 fed 6cb6ec1c2)を coord へ。**点検の指摘が在るまで 7e42342ce から動かさない。**
- 16:5x: rev(max_rows=0 で印が偽)と uix(2 回目の引きの warnings に例外の字)の要是正を、713 改 3 = 6b0ed6f9f(patch_r713z・出力 r713_truncated/zero_rows)と 714 改 2 = f1cb1e5fc(patch_r714w・出力 r714_timeout/fixed_words)に積んだ。主の照会の誤りで外へ出得る物の表は leak_table_r714.py(19fe5db94)で取った。ckb の照らし待ち → 返し *_fed_to_coord*r713-zero-rows-done* を 1 通(表も入れる)。r700 へ載せる app.py は fixed_words/r700_r623p(3d758b195a691cd4)。**分かった事: 認証なしの /v1/healthz が、接続の失敗で接続先(host:port)を出す。**
- 16:51: ckb 合格(枝 ckb 93c99977e の 1650)。返し 20270101-1651_fed_to_coord_rep_r713-zero-rows-done(枝 fed 90ac48093)で 2 回目の点検(追補 715 の D・範囲 7e42342ce..f1cb1e5fc)の一式を coord へ。**f1cb1e5fc から動かさない。** 前から在る漏れ(healthz の接続先・値の型の誤りで DB の値)は諮り待ちで、fed は直さない。
- 17:xx: 2 回目の点検(rev・uix)は f1cb1e5fc で合格(coord が手元の main に取り込んだ)。追補 716 の F(利用者の許し・手元だけ): /v1/healthz は "ng" だけ、/query・/ask の主の照会の誤りは決まった字 + neo4j の code の名まで、/cypher は替えない。= 枝 fed 60e2693a8(patch_r716.py・出力 r716_error_words/{live_r569,r700_r623p}・test_r716 63/63)。ckb の照らし待ち → 返し *_fed_to_coord*r716-error-words-done*。
- 716 で分かった事: AI の呼び出しの失敗(LLMInvocationError・LLMAuthError)は /query・/ask で 502/503 の detail に例外の字をそのまま返す(作り物の字と接続先が届くのを測った)。**直さずに coord へ**(頼みの 4)。部品 4 か所(federate_backend・dkg_router・dkg_eval)は別の口で、/query・/ask には届かない。使い捨ての neo4j は NEO4J_dbms_security_auth__max__failed__attempts=0 で起こす(違う合言葉の子で止めに掛かる)。
- r700 の下ごしらえ = 枝 fed 8af46f55c: app.py の部品を b40b6e0c08df3efb(716 の版)に、切り口別検索 53e793ec を OVER_DSTS で mount して替える。modes.with と件数の after は null(2 つ目の束の後に決まる)。parts/r700/with/ の前の部品(git の外)は作り直しの時に止まるので諮る。
- 17:44: ckb は 60e2693a8 を合格とした(枝 ckb d88d1a68a の 1743)。返しの便 20270101-1744_fed_to_coord_rep_r716-error-words-done(枝 fed f1ae9e3f0)を coord へ出した。AI の失敗の字(502・503)と評価の口の reason は決め待ちで、**返事まで直さない**。r700 の値の返しは、2 つ目の束の後に別の 1 通で出す。
- 17:46: coord の決め: AI の失敗の字と評価の reason は今回は直さない(棚卸し)。60e2693a8 は rev・uix の点検中で**動かさない**。r700 の部品の置き場は便 20270101-1746_fed_to_coord_rep_r700-parts-dir(枝 fed 8e8feafcd)で案 A(R700_PARTS_DIR だけ)・案 B(設定に置き場の名 + make_facility も上書きしない・推す)を出し、答え待ち。parts/r700/with/facility_api.py は git の中(2bc036cc7)で、今の make_facility は黙って上書きする。
- 18:0x: 60e2693a8 は rev・uix とも合格で main に入った = **固定**(uix の「次でよい物」= code を字に替える前に型を見る、は次に触る時)。案 B = 枝 fed 0b4d1c856: 置き場 parts/r700/with-r716(values_r700.parts_dir の 1 か所・parts_label)・make_facility も上書きしない。**次:** coord から「2 つ目の束を書き終えた」の知らせ → B の値を modes.with に書く → make_parts・make_facility・組み → 便 1 通(r700 の値・案 B・8af46f55c..)。
- 18:3x: 正本への経過の行の書き込みは 2 つとも済み = 手元の B eccf245cf4242449(2027-01-01 18:31 の版・節 291,993・結び 522,083)。dkb が V2 の一式・bkb が索引をこの版で作り直し中。**2 つの知らせを待って** r700 の値を埋め、台の通し(rig_e2e_r700)まで進める。それまで正本につながない・メモリは 2 人に譲る。
- 18:5x: 一式 = 私有 bswap_r715_NOT_FOR_V2(dkb 18:43 の版・目録の版の名 r715・差の表の形 r715-sha/1)。設定には expect_change・dkb_version r715・件数の after(0・3)を書いた(未定の間は must の欄を書けない = values_r700 の決まり)。確定の値は私有 bswap_r700_fed/values_with_draft_r715.json。**残り:** bkb の索引の知らせ → 手元の読むだけの箱で b_digest(compute_bdigest)・count_dump・見本(make_samples)・施設の見込み(verify_facility_local --recount)→ 確定 → 部品・組み → 台の通し(bkb の索引作りが終わってから・メモリ)。
- 19:32: r700 の値を一式 r715・索引 index-r712-rr で確定(B_DIGEST 57ce33472b15c49f・組んだ目録 a72c0a801cdcb358・部品なし a8e3c6bacc45c70a)。実の大きさの台 57/57。2 回目の点検に出す版 = 枝 fed 824f620e0(台本 845badea2)・範囲 034fd8a44..824f620e0。返し 20270101-1932(26c8c1e6e)。**点検の答えまで動かさない。** ckb の索引の照らしで外れれば索引の値だけ替えて組みと台を回し直す。部品なしの形を消すかは coord の決め待ち。差の表の字でない値は json.dumps(ensure_ascii=False, sort_keys=True)(dkb の答え)。
- 19:4x: coord の決め 1933: 部品なしの形は、利用者が API の部品を見送った時の控えとして残す(V2 への反映の後に消す)。索引は ckb 合格(1903)で差し替え不要。824f620e0 は rev・uix の 2 回目の点検中で動かさない。main の 1ed52466e は coord の誤りで fed の連絡箱を丸ごと取り込み、f05fe3084 で戻した — **main を取り込む前に git merge-tree で消える物が 0 かを見る**(9df5ac710 で取り込み・消え 0)。
- 20:17: 2 回目の点検(rev 1943・uix 1941)は要是正 → 直しは枝 fed 15a7c2fa0(差の道具の版 ad5eaa073)。門 = base_r700.entry_guard(許す名 R700_ROUND だけ・試しは R700_TESTBED=1 を試しの台本が自分で立てる)・送る行は `sh stage_r700.sh r700 <承認した目録の全桁>`・put は --approved・外の照らしは型(ACC_TYPES)と欠けと重なり・forms/nopart は消し、私有の控えは bswap_r700_fed/retired_nopart_20270101/ へ移した。試し 10 本 + test_r715 70/70。ckb に崩しを頼んだ(便 2017)。外れが無くなってから coord へ版を知らせる。**門の無い古い版に試しを当てる時は、偽の ssh・scp・一時の HOME・proxy 127.0.0.1:9・無い DOCKER_HOST で外へつなげない形に(自動の点検に 1 度止められた)。**
