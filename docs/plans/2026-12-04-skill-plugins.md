# ワークツリーにもスキルのプラグインを入れ、計画書の決まりを足す

## 背景

プロジェクトごとに使うスキルを、Claude Code のプラグインとして配るようになった。全体（`~/.claude/skills`）に入れているスキルはこのあと外す予定。手元でプラグインを使っているとき、Orca で作ったワークツリーでも同じものを使えるようにしておきたい。

また、このリポジトリには AI 向けの決まりを書いた文書がなく、タスクの計画を残す場所も決まっていない。

## やること

- 手元にプラグインの設定があれば、`.orca/setup.sh` がワークツリーにも同じプラグインを入れる
- `.claude/settings.local.json` を git の管理から外す
- `CLAUDE.md` を作り、計画書の決まりを書く

## 決まったこと

- プラグインの設定（`extraKnownMarketplaces` と `enabledPlugins`）は、コミットしない `.claude/settings.local.json` に書く。公開リポジトリなので、どのマーケットプレイスを使っているかをコミットするファイルに載せないため。
- setup は main チェックアウトの `.claude/settings.local.json` から `extraKnownMarketplaces` と `enabledPlugins` を読み、ワークツリーの `.claude/settings.local.json` にマージする（ほかの項目は残す）。そのあと `claude plugin marketplace add <source> --scope local` と `claude plugin install <plugin> --scope local` を実行する。マーケットプレイスを設定に書いただけでは CLI に認識されず、install が「not found in marketplace」で失敗したため、先に add する。どちらも何度実行しても同じ結果になる。
- main チェックアウトに設定がなければ、何も出さずに続ける。プラグインを使わない人の setup に警告を出さないため。`claude` や `jq` がないとき、インストールに失敗したときは、警告だけ出してセットアップを続ける。プラグインがなくてもアプリの開発はできるため。
- 廃案：コミットする `.claude/settings.json` にマーケットプレイスとプラグインを書き、setup で `--scope project` で入れる。公開リポジトリにマーケットプレイスの情報が載るため、やめた。
- 計画書は `docs/plans/` に置き、決まりは新しく作る `CLAUDE.md` に書く。AGENTS.md などほかの場所にはこれまで AI 向けの決まりを書いていなかった。

## 作業手順

- [x] `.orca/setup.sh` にプラグインのインストールを足す
- [x] `.gitignore` に `.claude/settings.local.json` を足す
- [x] `docs/worktree.md` の「Orca で使う場合」に、プラグインを入れることを書く
- [x] `CLAUDE.md` に計画書の決まりを書く
- [x] 新しいワークツリーでセットアップを実行し、手元に設定があるときはプラグインが入り、ないときは警告なしで続くことを確かめる
- [x] ブランチの履歴を1つのコミットにまとめ、PR の説明を書き直す
