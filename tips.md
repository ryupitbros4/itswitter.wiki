ここに使えそうな情報書き込んで下さい。
* Ruby on Rails
    * Ruby on Rails チュートリアル <http://railstutorial.jp/>
* Ruby
    * [初心者向け] RubyやRailsでリファクタリングに使えそうなイディオムとか便利メソッドとか <http://qiita.com/jnchito/items/dedb3b889ab226933ccf>
* DataBase

### 既存カラムを変更する
コマンドでマイグレーションファイルを作成する
```ruby
$rails g migration ChangeColumnToModel

def change
  change_column :restaurant, :num_people, :integer, null: false, default: 0
end
```

migrateする
```shell
$rake db:migrate
```
* HTML5
* CSS3

* github
### リモートにあるブランチをローカルに持ってくるコマンド
`git checkout -b new-branch origin/new-branch`