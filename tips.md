ここに使えそうな情報書き込んで下さい。


## Ruby on Rails
### redmine/redmine: Mirror of redmine code source - Official SVN repository is at https://svn.redmine.org/redmine - contact: @jbbarth or jeanbaptiste.barth (at) gmail (dot) com
Ruby on Railsを利用した実用的で有名なアプリケーション。デモサイトがあるので、その挙動とソースコードを照らしあわせると、Railsの勉強が捗ると思います。
<https://github.com/redmine/redmine>
### Ruby on Rails 4アプリケーションプログラミング
<http://gihyo.jp/book/2014/978-4-7741-6410-6>
### Ruby on Rails チュートリアル
<http://railstutorial.jp/>
### Rails テスティングガイド
<http://railsguides.jp/testing.html>
### assetsのprecompileについて
cssを使うために`stylesheet_link_tag`を使うと思いますが、そのまま使うとAssetsNotPrecompileになると思います。
そのため、/config/initializersで

`Rails.application.config.assets.precompile += %w( ファイル名.拡張子 )`
のように記述する必要があります。
また、assets precompileしたものは/public/assetsに生成されますが、これのせいでエラーが出るときがあります。
そのときは中身を消して、
`rake assets:precompile`
してください。

### 「ActionView::Template::Error (Undefined variable: "$alert-padding".)」というエラーへの対処
<https://github.com/twbs/bootstrap-sass/issues/863#issuecomment-128670686> の変更を加えた後、`$ bundle exec rake assets:precompile RAILS_ENV=production `→`$ git add .`→`$ git commit -m 'naoshita'`→`$ git push ${dokoka} master`

### 期待しているものと異なるコントローラのメソッドが呼ばれる
`$ rake routes`や<http://railsguides.jp/routing.html>でなんとかなると思います。

### startupでもrails使うなら これだけはやっとけ的 tips集
<https://speakerdeck.com/seri/startupdemorailsshi-unara-koredakehayatutokede-tipsji>

## Ruby
### [初心者向け] RubyやRailsでリファクタリングに使えそうなイディオムとか便利メソッドとか
<http://qiita.com/jnchito/items/dedb3b889ab226933ccf>

## DataBase
### database.ymlの扱いについて
database.ymlをdatabase.yml.exampleに変更したのでpullした後にdatabase.yml.exampleをdatabase.ymlにcopyしてください。理由は <https://github.com/ryupitbros4/itswitter/issues/30> を参照してください。

### 既存カラムを変更する
コマンドでマイグレーションファイルを作成する
```ruby
$rails g migration ChangeColumnToModel  (Modelを変更するModel名に変更する)

def change
  change_column :restaurants, :num_people, :integer, null: false, default: 0
end
```

migrateする
```shell
$rake db:migrate
```
### 「リレーショナルデータベース入門［新訂版]」
真面目にリレーショナル・データベースを学び始めたい人にお薦め。
<http://www.saiensu.co.jp/?page=book_details&ISBN=ISBN4-7819-1024-6>


## HTML5
## CSS3
## github
### リモートにあるブランチをローカルに持ってくるコマンド
`git checkout -b new-branch origin/new-branch`

以下のエラーが出た場合

```
fatal: Cannot update paths and switch to branch 'new-branch' at the same time.
Did you intend to checkout 'origin/new-branch' which can not be resolved as commit?
```
以下のコマンドで解決する

`git fetch --prune`

### 自分のブランチを強制的にリモートブランチに一致させる
`git fetch origin`

`git reset --hard origin/master`

### mergeを取り消す
<http://hacknote.jp/archives/12865/>

### 変更した部分の内、いくつかをステージングする
`$ git add -p .`

例えば、機能の実装とインデントの変更を一緒にやってしまって、それらを別個にコミットしたい、という時に便利。

## heroku

### `heroku run rake db:migrate` 等のコマンドで
```
Error: No app specified
Usage: heroku run --app APP
We don't know which app to run this on.
Run this command from inside an app folder or specify which app to use with --app APP
```

のようなエラーが出た場合

下記のように app オプションでアプリケーション名を指定すると正常に動きます。

`heroku run rake db:migrate --app 作成したアプリ名`

## ソフトウェアテスト
### ソフトウェアテスト入門　押さえておきたい<<要点・重点>>
おすすめ。
<http://gihyo.jp/book/2008/978-4-7741-3454-3>

### ソフトウェアテスト入門(1)
<http://openlab.dino.co.jp/wp-content/uploads/2008/02/software-test-1.pdf>
### itswitterのテスト実行方法
`$ cd ${RAILS_ROOT} && rake test`

## セキュリティ
### 体系的に学ぶ 安全なWebアプリケーションの作り方
<http://www.sbcr.jp/products/4797361193.html> めちゃくちゃおすすめ。琉大図書館に蔵書あり。 <http://opac.lib.u-ryukyu.ac.jp/cgi-bin/opc/opaclinki.cgi?ncid=BB05315804>
### 暗号技術入門 第3版 秘密の国のアリス
<http://www.hyuki.com/cr/> おもしろいです。おすすめ。琉大図書館に蔵書あり。 <http://opac.lib.u-ryukyu.ac.jp/cgi-bin/opc/opaclinki.cgi?ncid=BB19347547>