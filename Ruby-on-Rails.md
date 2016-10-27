## Tips
### assetsのprecompileについて
cssを使うために`stylesheet_link_tag`を使うと思いますが、そのまま使うとAssetsNotPrecompileになると思います。そのため、/config/initializersで

`Rails.application.config.assets.precompile += %w( ファイル名.拡張子 )`

のように記述する必要があります。
また、assets precompileしたものは/public/assetsに生成されますが、これのせいでエラーが出るときがあります。
そのときは中身を消して、

`rake assets:precompile`

してください。

### 「ActionView::Template::Error (Undefined variable: "$alert-padding".)」というエラーへの対処
<https://github.com/twbs/bootstrap-sass/issues/863#issuecomment-128670686> の変更を加えた後、

`$ bundle exec rake assets:precompile RAILS_ENV=production `

`$ git add .`

`$ git commit -m 'naoshita'`

`$ git push ${dokoka} master`

### 期待しているものと異なるコントローラのメソッドが呼ばれる
`$ rake routes`や<http://railsguides.jp/routing.html>でなんとかなると思います。

### ちょっと待った! Railsでgitリポジトリから除外すべきでないファイル:Gemfile.lockとdb/schema.rb
<https://techracho.bpsinc.jp/hachi8833/2014_02_07/15390>

## Reference
* redmine/redmine: Mirror of redmine code source - Official SVN repository is at https://svn.redmine.org/redmine - contact: @jbbarth or jeanbaptiste.barth (at) gmail (dot) com <https://github.com/redmine/redmine>

Ruby on Railsを利用した実用的で有名なアプリケーション。デモサイトがあるので、その挙動とソースコードを照らしあわせると、Railsの勉強が捗ると思います。

* Ruby on Rails 4アプリケーションプログラミング <http://gihyo.jp/book/2014/978-4-7741-6410-6>

* Ruby on Rails チュートリアル <http://railstutorial.jp/>

* Rails テスティングガイド <http://railsguides.jp/testing.html>

* startupでもrails使うなら これだけはやっとけ的 tips集 <https://speakerdeck.com/seri/startupdemorailsshi-unara-koredakehayatutokede-tipsji>