# zenn-contents

Zenn記事の管理用。`articles/` にMarkdownを置き、`published: true` にしてpushすると公開される。

## 書き方

```sh
npx zenn new:article   # 記事を作成（published: false の下書き）
npx zenn preview       # ローカルでプレビュー
```

- 公開: frontmatter を `published: true` にして main に push
- 下書き: `published: false` のままなら公開されない
