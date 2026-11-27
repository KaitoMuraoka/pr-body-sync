# pr-body-sync

レビュー修正などで PR 本文と実装内容が乖離したときに、ブランチの変更内容と GitHub 上の PR 本文を比較し、本文の修正案を提示する Agent Skill です。
承認を得てから `gh pr edit` で本文（とタイトル）を更新します。

An Agent Skill that compares your branch's changes with the GitHub PR description and proposes an updated description when they have drifted apart (written in Japanese).

## 前提

- [GitHub CLI](https://cli.github.com/) (`gh`) がインストール・認証済みであること
- インストールに使う [`skills` CLI](https://github.com/vercel-labs/skills) には Node.js 22.20 以上が必要です

## インストール

```sh
npx skills add KaitoMuraoka/pr-body-sync
```

Claude Code にグローバルにインストールする場合:

```sh
npx skills add KaitoMuraoka/pr-body-sync -g -a claude-code
```

## 使い方

PR のブランチをチェックアウトした状態で、エージェントに「PR 本文を実装に合わせて」と頼むか、`/pr-body-sync` を実行します。

1. PR 本文、差分、コミット履歴、PR テンプレートを読み取ります
2. 本文と実装の乖離を、根拠ファイル付きの表で示します
3. テンプレート（無ければ既存の章構成）に沿った本文案と、新旧の差分を提示します
4. 明示的な承認を得てから `gh pr edit` で反映します

承認前に PR を編集したり、コメントを投稿したり、`git push` したりすることはありません。

## License

[MIT](LICENSE)
