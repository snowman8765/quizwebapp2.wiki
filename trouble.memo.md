## Expressでapp.jsに記述する順序に注意
> 2016年5月27日：新規追加

ルーティングの設定やミドルウエアの設定はapp.jsに記述された順番に適用されるようで、これらには注意しなくてはいけない。
とくにルーティングとミドルウエアの設定が混在した時には問題が発生しやすい。
~~~js
// (1)〜(6)の順序で実行される

// 最初のルーティング設定
// この位置にルーティングミドルウエアが入る
app.get('path_to_somewhere', function(req, res) { // (1)
    :
});
app.get('path_to_somewhere', function(req, res) { // (2)
    :
});

app.use(someMiddleware); // (5)
app.use(otherMiddleware); // (6)

app.get('path_to_somewhere', function(req, res) { // (3)
    :
});
app.get('path_to_somewhere', function(req, res) { // (4)
    :
});
~~~
上記の対策としてExpress3ではapp.routerが利用できましたが、Express4では削除され使うことができません。
そのため、app.jsには正しい順序に気をつけて記述する必要があります。
~~~js
// (1)〜(6)の順序で実行される

app.use(someMiddleware); // (1)
app.use(otherMiddleware); // (2)

// 最初のルーティング設定
// この位置にルーティングミドルウエアが入る
app.get('path_to_somewhere', function(req, res) { // (3)
    :
});
app.get('path_to_somewhere', function(req, res) { // (4)
    :
});
app.get('path_to_somewhere', function(req, res) { // (5)
    :
});
app.get('path_to_somewhere', function(req, res) { // (6)
    :
});
~~~
おおよそ、ルーティングの設定はエラーハンドラーの設定の前辺りに記述するのが良さそうです。たぶん。

ちなみに、Express5ではapp.routerが復活するようですが、Express3とは異なり単なる参照になるようです。

参考：[逆引きメモ：expressの使い方](http://qiita.com/morou/items/06cbe49f64d56d31b793)  
参考：[Express 4 への移行](http://expressjs.com/ja/guide/migrating-4.html)  
参考：[Express 5 への移行](http://expressjs.com/ja/guide/migrating-5.html)

## HerokuでdevDependenciesのパッケージがインストール出来ない
> 2016年5月26日：新規作成

このためにgulpなどを利用してJavascriptの圧縮ファイルなどが作成できない問題が発生しました。
~~~sh
$ heroku run bash
~ $ gulp
bash: gulp: command not found
~~~

しかし、調べてみるとHerokuの設定を変更すればdevDependenciesも利用可能にできるようです。
~~~sh
$ heroku config:set NPM_CONFIG_PRODUCTION=false
$ heroku run bash
~ $ npm install --save-dev
省略
~ $ gulp
[02:32:44] Using gulpfile ~/gulpfile.js
[02:32:44] Starting 'default'...
省略
[02:32:45] Finished 'default' after 790 ms
~ $ exit
~~~
上記でgulpを利用できるようにしたあと、package.jsonの一部を修正してからpushすればHeroku上でgulpが実行されました。
~~~json
  "scripts": {
    "postinstall" : "gulp min",
    "start": "node ./bin/www"
  },
~~~

ただ注意書きにもありますが、Herokuではこれはあまりよく内容で、dependenciesに記述してほしいようですね。

参考：[Heroku Dev Center](https://devcenter.heroku.com/articles/nodejs-support)

## AngularJSでログイン情報を送れない
> 2016年5月24日：新規作成

以下のように$http.post()を使って見たのですが、どうもちゃんとデータが送れていないようです。
~~~js
$http.post("/v/users/login",{
  userid: $scope.user.userid,
  password: $scope.user.password
}).success(function(data) {
  console.log(data);
});
~~~

$http.post()ではなく$http()を利用するとできました。
~~~js
$http({
  method: 'POST',
  url: "/v/users/login",
  data: $.param({
    userid: $scope.user.userid,
    password: $scope.user.password
  }),
  headers: {'Content-Type': 'application/x-www-form-urlencoded'}
}).success(function(data) {
  console.log(data);
});
~~~
ポイントはheadersの指定と、$.param()を使ってデータを渡すことでした。

参考：[AngularJSでのHTTPrequest(主にPOST)にはまった件 #ng_jp](http://qiita.com/n0bisuke/items/3a6d6707ec9a1148a0b9)

----
## Jadeで連想配列を利用する
> 2016年5月23日：新規作成

Jadeで連想配列を使う事自体はできましたが、改行などを入れて見やすくするとエラーが発生してなかなかうまくできませんでした。
最終的には以下のようにすることでできました。
~~~jade
-
  var info = [
  {
    date: "2016年5月23日",
    type: "info",
    msg: "コメントテスト"
  },
  {
    date: "2016年5月23日",
    type: "info",
    msg: "コメント追加"
  }
  ];
~~~
注意としては、先頭のハイフンの前後にはスペースは入れてはいけないこと。あとはインデントを間違わないこと。

参考：[Multi-Line Array Literal #502](https://github.com/pugjs/pug/issues/502#issuecomment-41206825)

----
## AngularJSでControllerが2回呼ばれる
> 2016年5月23日：新規作成

console.log()やブラウザのログなどを見ていると、コントローラの処理が2回連続で行われていました。
自分で色々と試しても全然わからなかったのですが、同じトラブルの方がいて参考になりました。

原因はHTMLの方とルーティングの方で、そろぞれでコントローラを指定していたためだったようです。
~~~html
<div ng-controller="HogeController">xxxxx</div>
~~~
~~~js
angular.module('quizApp', ['ngRoute','quizApp.controllers'])
.config(['$routeProvider', function($routeProvider){
  $routeProvider
    .when('/hoge/foo/:id', {
      templateUrl: '/hogefoo.html',
      controller: 'HogeController'
    })
}]);
~~~
どちらかを削除すれば良いみたいです。

参考：[AngularJSでUI-router(routeProvider)を使うとcontrollerが複数回呼ばれる](http://mame0112.hatenablog.com/entry/2015/04/12/153426)

----
## アプリケーションが起動しない
> 2016年5月10日：新規作成

ログを見ると、ionicのコマンドがないなどのエラーが出ていました。
[テンプレートになるようなプロジェクト](https://github.com/driftyco/ionic-heroku-button)があったので、そのソースコードを参考にした結果、package.jsonとserver.jsの内容に問題があったようです。

現在は動作しますので、まずは[v0.0.1の時点でのソースコード](https://github.com/snowman8765/quizwebapp/tree/v0.0.1)を参考にしてください。

----
## 「app.json init」ができない
> 2016年5月10日：新規作成

「app.json init」を実行すると以下のようなメッセージが表示され、app.jsonの雛形が作成できない。
~~~sh
snowman8765:~/workspace (master) $ app.json init
/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/lib/heroku.js:153
        return config[key].url.match(/git@heroku\.com:(.*)\.git/)[1]
                                                                 ^

TypeError: Cannot read property '1' of null
    at /home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/lib/heroku.js:153:66
    at Array.map (native)
    at EventEmitter.module.exports.Heroku.deriveAppNamesFromLocalGitConfig (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/lib/heroku.js:152:8)
    at Command.<anonymous> (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/bin/cli:60:14)
    at Command.listener (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/node_modules/commander/index.js:301:8)
    at emitTwo (events.js:87:13)
    at Command.emit (events.js:172:7)
    at Command.parseArgs (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/node_modules/commander/index.js:615:12)
    at Command.parse (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/node_modules/commander/index.js:458:21)
    at Object.<anonymous> (/home/ubuntu/.nvm/versions/node/v4.4.3/lib/node_modules/app.json/bin/cli:234:9)
snowman8765:~/workspace (master) $ 
~~~
調べてみたら、[同じようなトラブルの人][20160510_1]を発見し、おそらくリポジトリのURLが「http://～」の形式ではなく「`git@XXX.com:hoge.git`」でないとダメみたい。
なので、以下のコマンドを入力してURLを変更しました。
~~~sh
git remote set-url heroku git@heroku.com:quizwebapp2.git
~~~
これでapp.jsonの雛形が生成されました。

----
## Herokuにデプロイできない
> 2016年5月10日：新規作成

デプロイ時に以下のようなメッセージが表示され、デプロイが失敗しました。
~~~
!     Push rejected, no Cedar-supported app detected
~~~
ディレクトリにindex.phpを置くことで解決しました。
~~~php:index.php
// index.php
<?php echo file_get_contents('index.html'); ?>
~~~


[20160510_1]: https://github.com/app-json/app.json/issues/22 "app.json init crashes #22"
