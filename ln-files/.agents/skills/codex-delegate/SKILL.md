---
name: codex-delegate
description: 方針が固まった実装、機械的な大量変更、テスト追加、別観点のレビューを `codex exec`・`codex review` でCodexに渡し、結果をレビューして取り込む。独立した実装を並列で渡す場合も使う。
---

# Codexへの委任

親が要件・方針・レビュー・統合・検証・報告を持ち、Codexは子として指示書の範囲だけを実装する。Codexの使用量は有限なので、指示書を固めてから渡し、往復を減らす。

作業ごとに一時フォルダ `<dir>`（Claude Codeではスクラッチパッドの下）を作り、指示書・結果・ログをそこに置く。

## 1. 指示書を書く

`<dir>/plan.md` に次を書く。完成条件は、Codexが会話を読まずに作業を終えられること。

- 目的、変更点、対象ファイル、受け入れ条件、やらないこと、検証方法
- 確定した技術スタック・リソース名・環境変数、禁止事項

経緯・会話の流れ・工数の目安は書かない。子の規則は次の手順で [`child-rules.md`](child-rules.md) を連結して渡すので、指示書には書かない。

## 2. 渡す

コマンドはバックグラウンドで起動し、終了の通知を待つ。

```sh
cat <dir>/plan.md ~/.agents/skills/codex-delegate/child-rules.md \
  | codex exec -C <repo> -s workspace-write -o <dir>/result.md - > <dir>/log.txt 2>&1
```

- **並列**：互いに同じファイルを触らない作業だけを並列にし、それぞれに `--worktree` を付ける。worktree は `~/.codex/worktrees/<id>/<repo>` に、現在のコミットから detached HEAD で作られる。未コミットの変更は入らないので、Codexが必要とする変更は先にコミットしておく。
- **`--worktree` なし**：Codexは `<repo>` を直接変更する。実行中は親が同じリポジトリを変更しない。
- `--dangerously-bypass-approvals-and-sandbox` は使わない。
- `<dir>/log.txt` の冒頭の `workdir:` が作業場所、`session id:` がセッションID。
- 追加の指示は `codex exec resume <session id> "<追加指示>"` で同じセッションに送る。並列時に `--last` は使わない。
- 失敗したら `<dir>/log.txt` で原因を確かめ、指示書を直してから渡し直す。

## 3. 受け取る

`<dir>/result.md` の報告は手がかりとして読み、そのまま利用者への報告に使わない。

1. `git -C <workdir> status` と `git -C <workdir> diff` で差分を全部読み、指示書の受け入れ条件と AGENTS.md の「利用者に見える変更」「実装方針」に照らしてレビューする。直す点は `resume` でCodexに戻すか、小さければ自分で直す。
2. worktree の場合は、差分を元のリポジトリに取り込み、worktree を消す。

   ```sh
   git -C <workdir> add -A
   git -C <workdir> diff --cached --binary > <dir>/change.patch
   git -C <repo> apply --3way <dir>/change.patch
   git -C <repo> worktree remove --force <workdir>
   ```

3. テスト・ビルドを親が実行し、AGENTS.md の Git 操作の規則に従ってコミットする。

## 別観点のレビュー

`codex review` には作業場所の指定がないので、対象のリポジトリで実行する。対象の指定（`--uncommitted`・`--base <branch>`・`--commit <sha>`）と観点の文章は同時に使えない。

```sh
cd <repo> && codex review --base <branch> > <dir>/review.md 2>&1        # 標準のレビュー
cd <repo> && codex review "<対象と観点>" > <dir>/review.md 2>&1          # 観点を指定するレビュー
```

観点を指定するときは、文章の中で対象（例：`<branch>` との差分）も書く。指摘は親が妥当性を判断してから扱う。
