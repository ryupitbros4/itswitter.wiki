ここに使えそうな情報書き込んで下さい。
* Ruby on Rails
* Ruby
* DataBase

### 既存カラムを変更する
コマンドでマイグレーションファイルを作成する<br>
$rails g migration ChangeColumnToModel<br>

def change<br>
change_column :users, :uuid, :string, null: false, default: 0<br>
end<br>

migrateする
$rake db:migrate

* HTML5
* CSS3