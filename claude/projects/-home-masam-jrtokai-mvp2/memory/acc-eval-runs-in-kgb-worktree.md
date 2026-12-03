---
name: acc-eval-runs-in-kgb-worktree
description: acc の評価(run_agent ask)は kgb の作業ツリーで走り、未コミットの直しが回の版の指紋に入る・走っている間は指紋のファイルを直さない(2026-12-02・kgb)
metadata:
  node_type: memory
  type: feedback
  originSessionId: 85f25ae1-06b2-4f77-8b2b-5e740c5782d5
  modified: 2026-12-02T01:32:10.625Z
---

acc の評価の命令は `env -C ~/jrtokai-mvp2-kgb … run_agent.py ask` の形で、kgb の作業ツリーの字をそのまま使う。run_agent は回ごとに、API の実装の指紋 api_impl(kb_api・check_input・graph_digest・ingest・kg_conn・vocab_build)と、エージェントの指紋 agent_impl(cli_probe・mcp_kb・run_agent)を計る。2026-12-02 に、acc が指示文 第 3 版を測っている間、kgb が check_input.py を未コミットで直した(図面の型 v0.10)。その回の指紋が、コミットに無い版になった(10:23〜10:31:52・戻して acc と coord に知らせた)。

**Why:** acc の回の再現と、版のそろいが崩れる。答えが変わらなくても、どの版で走ったかが言えなくなる。

**How to apply:** 作業ツリーで直す前に `pgrep -af 'run_agent.py|acc_qa_eval'` で acc の回を見る。走っていれば、指紋に入るファイルは scratchpad で作って試し、回が終わってから入れてすぐコミットする。指紋に入らないファイル(scripts/drawing/ など)は直してよい。[[no-tool-edits-while-runs-record-version]] と同じ型の落とし穴。
