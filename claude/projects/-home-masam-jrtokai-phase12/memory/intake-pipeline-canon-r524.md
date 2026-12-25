---
name: intake-pipeline-canon-r524
description: 決370 追補 524 = 事故摘録の登録の手順の正本・スキル・止める検査・名伏せの共通の部品の置き場と、利用者の意図
metadata:
  type: project
---

利用者の指示(2026-12-24): 登録の時に、今回の名伏せと設備認識の手法が**確実に**当たるよう、手順を明文化・スキル化し、参照場所を決める。名伏せの処理は、mvp2 などほかのプロジェクトでも使えるように配る。

**Why:** 登録の入口(ingest_pipeline)の必須の段に、駅の名の守り・個人の情報の伏せ・設備の層が入っておらず、入口の補完辞書も 9 月 25 日の版のままだった。文書だけでは確実に当たらない。

**How to apply:** 正本は docs/運用_事故摘録の登録パイプライン_v1.md の 1 本だけを直す。入口はスキル accident-intake。止める検査と刻み 0(道具で登録を断る)は、利用者の承認の後に入れる。名伏せの kit の置き場は ~/shared-rules/skills/protection/personal-info-masking/ で、顧客に依る語を入れず、push の前にファイルの一覧と点検の結果を利用者に見せる。[[place-name-check-before-commit]] [[acc-number-collision-stop-20261222]]
