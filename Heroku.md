## Tips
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

###herokuのDBにアクセス
```
$heroku pg:psql --app suitell
```

## Reference
- Heroku Dev Center <https://devcenter.heroku.com/>