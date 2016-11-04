## Tips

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

## Reference
* SQLアンチパターン <https://www.oreilly.co.jp/books/9784873115894/> 付録Aに正規化のルールが短くまとまっています。

* 達人に学ぶDB設計 徹底指南書 ～初級者で終わりたくないあなたへ <http://www.shoeisha.co.jp/book/detail/9784798124704> 

* 「リレーショナルデータベース入門［新訂版]」 <http://www.saiensu.co.jp/?page=book_details&ISBN=ISBN4-7819-1024-6>
真面目にリレーショナル・データベースを学び始めたい人にお薦め。
