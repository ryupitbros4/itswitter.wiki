## Tips
### [クラスインスタンス変数](http://qiita.com/mogulla3/items/cd4d6e188c34c6819709)
例えば、SessionsControllerクラスで、ログインしたユーザのusersテーブルのレコードを参照して、他のクラスで自由に使いたい。そんな時は、この変数を使えば良いと思う。

### associationメソッドについて
association設定したモデルでインスタンスを作ると、そのインスタンスは特殊なメソッドを得ることができます。詳しくは[この](http://ruby.studio-kingdom.com/rails/guides/association_basics#2)ページを見てください。

まず、'ぼのぼのあきお'が投稿したコメントの一覧を取得します。

`user = User.where(name: 'ぼのぼのあきお')`

`@user_comments = user.comments`

（users.idから見て、commentsテーブルのレコードはhas_many関係なので、インスタンスの後ろのメソッドは複数形[.comments]）

'ぼのぼのあきお'が'いいね'したコメントの一覧を取得。

`@pressed_user_comments = user.pressed_users.comments`

（pressed_users.comment_idから見て、commentテーブルのレコードはbelongs_to関係なので、インスタンスの後ろのメソッドは単数形[.comment]）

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

### 作業ブランチでデータベースの型に大きな変更点があった場合に、masterブランチでサーバーを起動すると問題が出てしまう
作業ブランチで一度migrateしてしまうと、masterブランチの方にもデータベース関連の影響が出てしまう。ここで記述する解決方法はデータベースのテーブルを一度全て消してmasterでmigrateする解決方法なので、一概に良い方法とは言えない。他に良い解決方法があるならばこの項目を消して書いて欲しい。
```
psql itswitter_development #データベースにアクセス
drop schema public cascade; #テーブルを削除
create schema public; #作成
```
後はmasterでrake db:migrateすればok

## Reference
* SQLアンチパターン <https://www.oreilly.co.jp/books/9784873115894/> 付録Aに正規化のルールが短くまとまっています。

* 達人に学ぶDB設計 徹底指南書 ～初級者で終わりたくないあなたへ <http://www.shoeisha.co.jp/book/detail/9784798124704> 

* 「リレーショナルデータベース入門［新訂版]」 <http://www.saiensu.co.jp/?page=book_details&ISBN=ISBN4-7819-1024-6>
真面目にリレーショナル・データベースを学び始めたい人にお薦め。
