# 開発環境の準備メモ(Windows)
node.jsとnpmをインストーラを使わずに、ポータブルにインストールしてみました。

以下の環境を準備します。

0. [gitのインストール][git]
0. [node.jsのインストール][node]
0. [npmのインストール][npm]

[git]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[node]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#nodejs%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[npm]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#npm%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB

## gitのインストール
0. zzz
0. zzz

## node.jsのインストール
0. 公式サイトよりEXEファイルをダウンロードする。

0. 任意のフォルダに保存する。今回は「W:\node\4.4.4」に保存。

0. nodeフォルダに以下の内容のCMDファイルを作成する。今回は「W:\node\node_cmd.cmd」に保存。「node.cmd」以外の名前なら問題なし。
  ~~~cmd
  @echo off
  set NODE_HOME=%cd%\4.4.4
  set PATH=%NODE_HOME%;%PATH%;%cd%
  set NODE_PATH=%NODE_HOME%\node_modules\npm\node_modules;%NODE_HOME%\node_modules\npm
  rem node // 削除
  cmd
  ~~~

0. エクスプローラなどから「W:\node\node_cmd.cmd」を実行して、コマンドプロンプトが開くことを確認する。

0. コマンドプロンプトで以下のコマンドを実行して、nodeが動作することを確認する。
  ~~~sh
  W:\node>node -v
  v4.4.4
  ~~~

0. 以上。

参考：[node.jsとnpmをポータブルで使う（Windows版）][node.1]

## npmのインストール
0. gitをインストールしておく。

0. node.jsをインストールしたフォルダに移動し、「node_modules」というフォルダを作成する。
  ~~~sh
  cd node\4.4.4
  mkdir node_modules
  cd node_modules
  ~~~

0. 以下のコマンドを実行してGITHUBからnpmを取得する。
  ~~~sh
  git clone https://github.com/isaacs/npm.git
  ~~~

0. 「npm」フォルダに移動し、以下のコマンドを実行する。(不要かもしれない)
  ~~~sh
  cd npm
  git submodule update --init --recursive
  ~~~

0. 以下のコマンドを実行して、インストールする。
  ~~~sh
  node cli.js install -gf
  ~~~

## 参考一覧
+ [node.jsとnpmをポータブルで使う（Windows版）][node.1]
[node.1]: https://webgoto.net/239/

+ [[node.js]windows環境にnpmをインストール][npm.1]
[npm.1]: http://ccraft.jp/node-jswindows%E7%92%B0%E5%A2%83%E3%81%ABnpm%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB.html