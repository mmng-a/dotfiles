# 麻生昌志 共通設定（Claude Code）

@~/.agents/AGENTS.md

上の AGENTS.md（Codexと共通）が正本。ここにはClaude Codeだけに必要なことを書く。

## Codexとの分担

Claude Codeは親として動き、Codexを子として使う。Claudeが他のエージェントの子になることはない。Codexへの渡し方・受け取り方は `codex-delegate` スキルに従う。

AGENTS.md の「サブエージェント」の規則は、Claude Codeでは次のように読む。

| 担当 | やること |
| --- | --- |
| Claude（親） | 要件・前提の確認、調査、方針、タスク分割、Codexへの指示書、差分レビュー、統合、検証、報告 |
| Codex（子） | 方針が固まった実装の本体、機械的な大量変更、テスト追加、別観点のレビュー |
| Claudeのサブエージェント | 並列の調査・読み込み（実装はCodexに渡す） |
| Claude自身 | 自明な局所変更、指示書を書く方が重い小作業 |

## Notion

社内の正本はNotion。作業別ルール：

- PRレビュー・小修正・実装計画：https://app.notion.com/p/67de6b1b97c44a3e8525ae35abb1cb2c
- 社内Notionマップ：https://app.notion.com/p/b6b911ab0a324f59b80911b3a162070a
- タスク起票・更新：https://app.notion.com/p/b2d0d14d2c4246c5a3405d1b4b24fd0a
- 日報まとめ：https://app.notion.com/p/a8ce2efe140a40f8967161ad7b998130

元はNotion AI向け。computer・GitHub MCP の記述は `gh`・`git`・手元のシェルに読み替える。Git操作の規則は AGENTS.md を優先する。

## リポジトリ側

`AGENTS.md` を正本にし、リポジトリの `CLAUDE.md` は `@AGENTS.md` の1行にする。
