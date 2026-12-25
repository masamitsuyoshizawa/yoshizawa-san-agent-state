---
name: pdf-v18-applied-20261225
description: 事故の PDF の版 18 は 12-25 20:55 に V2 へ載った(照らし全部合・止まり 35.9 秒)。SAT は 1 束約 38 分で流し中
metadata:
  type: project
---

V2 の事故の PDF の置き場は /opt/pdf-v18/raw(12-25 20:55 切り替え・追補 596・8,226 ファイル全部合・外の止まり 35.9 秒)。前の箱 -pre-pdf18 と /opt/pdf-v171 は 12-30 まで残す。

**Why:** 伏せ過ぎた場所・所属・路線の 12,632 所を戻した版。残る 140 所は次フェーズで実施予定。
**How to apply:** 戻しは deploy/kg_api_v2/pdf_v18 の rollback。SAT は 12-25 19:37 に再開し、終わりは 12-26 19〜22 時の見込み(推定)。終わるまで SAT の同じ事故データに足し引きしない。改名の直後に控えの保存が落ちると手の rollback も止まる穴が共通部品 ec2_r446.py に在る(rev 12-25 20:48)= rescue_pdf18.sh の形で救う。関連: [[v2-write-path-rehearse-same-shape-20261225]]
