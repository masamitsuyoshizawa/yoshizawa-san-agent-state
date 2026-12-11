---
name: accident-id-accr-8digit-serial
description: 事故摘録の ID は ACCR + 8 桁の通番(2026-12-11 利用者の指示・ACCRYYYYMMDD-nnnn は廃止)・700 件も含め発生日の古い順・v2 は旧 ID と両方で引ける
metadata:
  node_type: memory
  type: project
  originSessionId: 33062a8e-fea8-4862-bc8f-2385b718c852
  modified: 2026-12-11T12:20:47.811Z
---

事故摘録の ID は **ACCR + 8 桁の通番**(ACCR00000000 から・削除は欠番・番号を再び使わない)。前の形 ACCRYYYYMMDD-nnnn(決367 の採番)は替える(2026-12-11 利用者の指示・決367 追補 264)。

- 一括追加では、今 B にある 700 件(acc:0001〜0700)も含め、発生の日の古い順に 00000000 から振る。同じ日は原本のファイル名の順、発生の日が読めない事故は日付のある事故の後にまとめる(利用者の決め)。
- 振るのは A4 の stage1 が全件そろった後に 1 度(順が全体の日付で決まるため)。それまでは仮の ID で取り込み・演習を進める。今は送らない件(b003・b005・門で飛ばした件・字の無い PDF 54 件)にも番号は振る。
- v2 の API は、旧 ID(acc:NNNN・ACCRYYYYMMDD-nnnn)と新 ID の両方で引ける。v1 は替えない。
- 今後の Web の画面からの 1 件ずつの追加は、台帳の最大の番号 + 1 を自動で振る。

**How to apply:** 新しい連絡・設計で ID の形を書く時はこの形にする。古い資料の ACCRYYYYMMDD-nnnn を見ても、それは旧 ID(別名)として扱う。関連 [[r367-jr-id-and-single-intake-bkb]] [[masking-frozen-full-intake-first]]
