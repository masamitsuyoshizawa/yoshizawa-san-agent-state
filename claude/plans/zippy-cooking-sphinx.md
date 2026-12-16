# 計画: Codex のセッションの権限を上げ、coord の代役 coordx を用意する(coord・2026-12-14)

## 0. 背景(Context)

- 利用者の指示(2026-12-14): 「coord の管理上必要な部分を除き、Claude Code のセッションと同等の全ての権限を Codex のセッションにも付与する。セキュリティ対策はこちらで行う。coord の Claude Code がトークン残量の問題で使えない場合、Codex の新しいセッション(*-coordx)が一時的な代役を担えるようにする。jrtokai-phase12-coordx を参考に。」
- 利用者の答え(2026-12-14): Codex のセッションにも、顧客の図面と `data/` の下を開く事を許す(coord と同じ)。決118 §4.3・決128 §2.2 の「Codex は開かない」をこの範囲で改める。
- 参考にした物(姉妹 A): `AGENTS.md` の「共通 — Codex のセッションの権限」と「§D coord の代役」・`docs/運用_coord代役_codex_20261214.md`・`docs/COORD_STATE.md`・`.ai-hub.json` の `agents.coordx`(kind codex)。
- 今の本プロジェクト: `AGENTS.md` の §A(icx)・§C(rev)は、自ツリーの git 追跡ファイルだけを読み、`data/` を開かず、コードを書かず、コミットは coord が代行する。

## 1. 変える物

| 物 | 中身 |
|---|---|
| `AGENTS.md` | (1) 頭の表に `coordx`(§D)を足す。(2) 新しい節「共通 — Codex のセッションの権限」(icx・rev・coordx に当てはまる・iag は除く): §A 2・§C 1〜2 の「読まない・開かない・実装しない・コミットしない」より優先し、Claude Code のセッション(coord の管理を除く)と同じ権限。読む(他の作業ツリー・`data/`・顧客の図面を含む)・書く/実装する/自分の枝にコミット(git 外の成果は `data/` の下の自分の置き場)・回す(試験・台本・AI の読み)。守る事は CLAUDE.md の全て(顧客の資料をコミットしない・`git add -A` を使わない・漏洩の点検・連絡の書き方・統制語彙とスキーマとプロンプトの変更は人の承認・人手確認の決まり)。**持たない物(coord の管理)**: main への取り込みと origin への push・`INBOX.md` と索引の配り・dec を書く事と利用者に諮る事・LOCKS の裁き・ai-hub の reset・共通の置き場(zumen-agent)への push・スキルの束の正本の承認。役割(icx = 独立の案出し・他の案を先に読まない、rev = 批判と監査・相手の結論に合わせない)はそのまま。(3) §D coordx(作業ツリーが `-coordx` の時だけ・利用者が指名した時だけ働く・手順は運用の文書) |
| `docs/運用_coord代役_codex_20261214.md`(新) | 姉妹 A の文書を本プロジェクトに合わせる: 担う物(連絡の受け取りと配り・返事の取り込みと代行のコミット・main への早送り(文書と rev 合格のコードまで)・利用者への報告と諮り・答えの dec への記録・人手確認の画面の配り(iag の点検の合格した物))・担わない物(新しい段の立ち上げ・CLAUDE.md と AGENTS.md の変更・origin への push のうち利用者の承認の無い物・スキルの束の共通の置き場への push)・立ち上げ方・最初に読む物・日々の回し方・戻し方 |
| `docs/COORD_STATE.md`(新) | coord の引き継ぎ(今の待ち・利用者に諮る予定・進行中の回し・直近の決め・画面の口)。今の状態で書く |
| `CLAUDE.md` | §5 の表に coordx の行。§6 に「coord は区切りごとに `docs/COORD_STATE.md` を書き直す」を 1 行 |
| `docs/comms/SESSIONS.md` | coordx の行・icx・rev の備考を権限の節に合わせる |
| 作業の木 | `git worktree add -b coordx ../diagram-dynfw-phase0-coordx main` |
| `.ai-hub.json` | `agents.coordx`(kind codex・name「coord の代役(Codex)」)。次に窓を起こした時から現れる |
| `docs/comms/` の dec | 決255: 権限の拡大(決118 §4.3・決128 §2.2 の改め)と coordx の取り決め |

- 変えない物: iag(Antigravity)の権限・CLAUDE.md の絶対規則・顧客の資料をリポジトリに入れない決まり。

## 2. 検証

1. 漏洩の点検(禁止語・断片)を変えた文書に回し、通った時だけコミット・push。
2. `git worktree list` に coordx が在る。`python3 -B scripts/comms_index.py`・`comms_dispatch.py --write-inbox` が通る(coordx を宛先として受け付けるか確かめ、要れば台本の宛先の表に足す)。
3. `ai-hub status` で設定が読める事(窓は次の起動から)。
4. icx・rev へ、権限の節を読んだ旨の ack を頼む info を送る(自動の知らせ)。

## 3. 限界

- 代役の Codex は coord の会話の記憶を持たない。COORD_STATE.md と記録で引き継ぐ。coord の覚え(`~/.claude/projects/…/memory/`)は読めるが書き換えない。
- 顧客の資料が OpenAI のモデルに送られる経路が開く(利用者の判断・セキュリティ対策は利用者)。
