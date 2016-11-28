## Topics
* [コードレビューの観点](https://github.com/ryupitbros4/itswitter/wiki/%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E8%A6%B3%E7%82%B9)

## Tips

### gitのタグ付け方法
```
$git tag -a タグ名(v1.0など) -m 'タグのコメント'
$git push origin タグ名
タグの一覧確認
$git tag
```

### リモートにあるブランチをローカルに持ってくるコマンド
`git checkout -b new-branch origin/new-branch`

以下のエラーが出た場合

```
fatal: Cannot update paths and switch to branch 'new-branch' at the same time.
Did you intend to checkout 'origin/new-branch' which can not be resolved as commit?
```
以下のコマンドで解決する

`git fetch --prune`

追記：`git fetch origin pull/番号/head:ブランチ名` でも可能。番号はPR番号を書く。

### 自分のブランチを強制的にリモートブランチに一致させる
`git fetch origin`

`git reset --hard origin/master`

### mergeを取り消す
<http://hacknote.jp/archives/12865/>

### 変更した部分の内、いくつかをステージングする
`$ git add -p .`

例えば、機能の実装とインデントの変更を一緒にやってしまって、それらを別個にコミットしたい、という時に便利。

## Reference
- Git - Book <https://git-scm.com/book/ja/v2> 実際スゴイ。
- 複数の作業環境から変更が同一ブランチにpushされるGitリポジトリについて、リモートにある内容を確実に手元に反映する <http://www.clear-code.com/blog/2016/9/2.html>