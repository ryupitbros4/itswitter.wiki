## Tips
### bootstrap4への移行方法
[ここのブランチ](https://github.com/ryupitbros4/itswitter/pull/206)のメモ。(実行しないため、ここに移しました。)

[bootstrap4のgem](https://github.com/twbs/bootstrap-rubygem)に従い、以下を行う。
* gemの追加 `gem 'bootstrap', '~> 4.0.0.alpha5'`
* sprockets-railsのバージョン確認
* `app/assets/stylesheets/application.scss`に`@import "bootstrap";`を書く
* `*=require`などの削除
* tetherは無視
* `@import "bootstrap-sprockets";`を削除

`bundle install`と`bundle rake db:migrate`をしてください。

## Reference
### Introduction &middot; Bootstrap
"Components"に、Bootstrapでのボタンの装飾方法などが載っている。
<https://v4-alpha.getbootstrap.com/getting-started/introduction/>