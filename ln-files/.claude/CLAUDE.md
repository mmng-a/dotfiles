# 麻生昌志 共通設定（Claude Code）

@~/.agents/AGENTS.md

上の AGENTS.md（Codexと共通）が正本。ここにはClaude Codeだけに必要なことを書く。

## Codexとの分担

Claude Codeは親として動き、Codexを子として使う。Claudeが他のエージェントの子になることはない。Codexへの渡し方・受け取り方は `codex-delegate` スキルに従う。

Claudeはプランの上限が低く、すぐに使用量の制限に達する。そのため、できる限りの作業をCodexに渡し、Claudeの使用量を判断とレビューに充てる。

- AGENTS.md の「サブエージェント」は、Claude CodeではCodexを指す。Claude Codeのサブエージェント（Agentツール）は使わない。
- やることが決まった作業は、種類を問わずCodexにまとめて渡す。実装に加え、設定ファイルの変更、ツールの導入・設定、ファイルの移動・整理、広い調査・読み込み、検証も含む。
- 互いに同じファイルを触らない作業は、Codexに並列で渡す。

| 担当 | やること |
| --- | --- |
| Claude（親） | 要件・前提の確認、方針を決めるための最小限の確認、方針、タスク分割、Codexへの指示書、差分レビュー、統合、利用者への報告 |
| Codex（子） | やることが決まった作業すべて |

Claudeが自分で手を動かすのは、次のどちらかに当たる場合に限る。

- 1か所・数行の変更で、指示書を書くより早く終わる
- 利用者と確認しながら方針を決める作業

## Notion

社内の正本はNotion。作業別ルール：

- PRレビュー・小修正・実装計画：https://app.notion.com/p/67de6b1b97c44a3e8525ae35abb1cb2c
- 社内Notionマップ：https://app.notion.com/p/b6b911ab0a324f59b80911b3a162070a
- タスク起票・更新：https://app.notion.com/p/b2d0d14d2c4246c5a3405d1b4b24fd0a
- 日報まとめ：https://app.notion.com/p/a8ce2efe140a40f8967161ad7b998130

元はNotion AI向け。computer・GitHub MCP の記述は `gh`・`git`・手元のシェルに読み替える。Git操作の規則は AGENTS.md を優先する。

## リポジトリ側

`AGENTS.md` を正本にし、リポジトリの `CLAUDE.md` は `@AGENTS.md` の1行にする。
