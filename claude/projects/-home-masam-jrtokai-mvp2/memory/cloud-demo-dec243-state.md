---
name: cloud-demo-dec243-state
description: クラウドのデモ(決243・決244)の状態と置き場・専用 VPC で立て直した訳(既定 VPC の別チームの bedrock-runtime VPCE)・載せ替えの手順の要点(2026-11-30)
metadata:
  type: project
---

2026-11-30、利用者の指示で第 1 版のデモを CloudFront → EC2(東京)に立てた(決243)。Bedrock は会社の管理者の方針でアプリケーション推論プロファイル(AIP)で呼ぶ(決244・sat-jrtokai-sonnet5 / sat-jrtokai-opus5-5)。

- 置き場: `~/jrtokai-mvp2/data/private/aws_deploy/`(.env = ID・合言葉・秘密のヘッダー・AIP の ARN・資源の id、resources.md = 作った物の記録、aip.txt)。git・連絡文に値を書かない。
- 構成: CloudFront(キャッシュ無し・WAF で 3 つの接続元だけ)→ 専用 VPC の EC2 の 80(CloudFront の prefix list だけ・秘密のヘッダー)→ Caddy(ヘッダー → Basic 認証の順・route)→ app:8741 + neo4j。管理は SSM(22 は開けない)。
- 既定の VPC には、別のチーム(財務系)の bedrock-runtime の VPC エンドポイント(プライベート DNS)が在り、許可の外のグループからは Bedrock に届かない。触らず、専用 VPC(10.42.0.0/16)で立て直した。
- 載せ替え: 束を tar → S3(非公開)→ SSM で取り込み。.env は S3 経由で渡し、**取り込みの命令が終わってから** S3 から消す(先に消して 404 になった)。code だけの差し替えは .env を退けてから。
- タグ: EC2 と EBS は作る時から CmBillingGroup=sat-jrtokai([[aws-demo-tags-cmbillinggroup]])。

**How to apply:** 締め(12-01 09:00)の後に kgb の束で載せ替え、外から 401/200・入口 403・WAF 403・Bedrock の通しを照らしてから利用者に URL を案内する。片付けは resources.md の逆順。

**落とし穴(2026-11-30):** coord が code を差し替えて app を立て直した直後、利用者がクラウドの「AI に聞く」を使い、API が立ち上がる前で道具が 3 回とも UNAVAILABLE になった。エージェントは探さないまま、資料にも問いにも無い数 2 件を含む答えを書いた(not_searched・390 秒)。直しを kgb に頼んだ(道具が全部届かない時は中身を書かない・API が立つまで /demo/ask を受けない)。**載せ替えは、利用者に「今から数分止まる」と先に知らせ、health を待ってから案内する。**
