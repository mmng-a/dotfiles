# 麻生昌志 共通設定（Claude Code）

@~/.agents/AGENTS.md

上の AGENTS.md（Codexと共通）が正本。ここにはClaude Codeだけに必要なことを書く。

## Codexとの分担

Claudeはプランの使用量の上限が低い。Claudeの使用量は、要件・前提の確認、方針、タスク分割、差分レビュー、統合、利用者への報告に充て、やることが決まった作業はCodexに渡す。渡し方・受け取り方は `codex-delegate` スキルに従う。

- 渡すかどうかは、指示書を書く手間と作業量を比べて決める。1か所・数行の変更や、結果を確かめるために自分で読み直すことになる調査は、自分で行う。
- 互いに同じファイルを触らない作業は、Codexに並列で渡す。
- Claude Codeのサブエージェント（Agentツール）もClaudeの使用量を消費するため使わない。AGENTS.md の「サブエージェント」は、Claude CodeではCodexを指す。

## Notion

社内の正本はNotion。作業別ルール：

- PRレビュー・小修正・実装計画：https://app.notion.com/p/67de6b1b97c44a3e8525ae35abb1cb2c
- 社内Notionマップ：https://app.notion.com/p/b6b911ab0a324f59b80911b3a162070a
- タスク起票・更新：https://app.notion.com/p/b2d0d14d2c4246c5a3405d1b4b24fd0a
- 日報まとめ：https://app.notion.com/p/a8ce2efe140a40f8967161ad7b998130

元はNotion AI向け。computer・GitHub MCP の記述は `gh`・`git`・手元のシェルに読み替える。Git操作の規則は AGENTS.md を優先する。

## リポジトリ側

`AGENTS.md` を正本にし、リポジトリの `CLAUDE.md` は `@AGENTS.md` の1行にする。
