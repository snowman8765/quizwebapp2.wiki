# 開発環境の準備メモ(Windows)
node.jsとnpmをインストーラを使わずに、ポータブルにインストールしてみました。

以下の環境を準備します。

0. [curlのインストール][curl]
0. [gitのインストール][git]
0. [node.jsのインストール][node]
0. [npmのインストール][npm]
0. [nodeで利用するツールなど][node.tool]

[curl]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#curl%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[git]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[node]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#nodejs%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[npm]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#npm%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
[node.tool]: https://github.com/snowman8765/quizwebapp/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99%E3%83%A1%E3%83%A2(Windows)#node%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AA%E3%81%A9

## curlのインストール
> 2016年5月15日：新規作成

0. 公式サイトからcurlのwindows版をダウンロードする。

0. SSLが含まれていれば今回は良さそうなので、とりあえず「Download RTMP, SSH2, SSL, SSPI Version」をダウンロードする。  
(「Download WITHOUT SSL」でなければ良さそう。)

0. 任意のフォルダに解凍する。今回は「W:\curl」に保存した。

0. 以上です。

参考：[curlの公式サイト][curl.1]

## gitのインストール
> 2016年5月15日：新規作成

0. 公式サイトから「PortableGit-2.8.2-32-bit.7z.exe」をダウンロード。  
(https://git-scm.com/download/win を開くとインストーラのダウンロードが始まるが停止して、画面内にある「32-bit Git for Windows Portable.」を選択する。)

0. ダウンロードしたファイルを実行し、任意のフォルダにインストールする。今回は「W:\PortableGit」にした。

参考：[gitの公式サイト][git.1]

## node.jsのインストール
> 2016年5月15日：新規作成

0. 公式サイトよりEXEファイルをダウンロードする。

0. 任意のフォルダに保存する。今回は「W:\node\4.4.4」に保存。

0. nodeフォルダに以下の内容のCMDファイルを作成する。今回は「W:\node\node_cmd.cmd」に保存。「node.cmd」以外の名前なら問題なし。
  ~~~cmd
  @echo off
  set CURLDIR=%cd%\..\curl
  set GITDIR=%cd%\..\PortableGit
  set NODE_HOME=%cd%\4.4.4
  set PATH=%PATH%;%CURLDIR%;%GITDIR%\cmd;%NODE_HOME%;%cd%;%GITDIR%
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

0. 以上です。

参考：[node.jsとnpmをポータブルで使う（Windows版）][node.1]  
参考：[node.jsの公式サイト][node.0]

## npmのインストール
> 2016年5月15日：新規作成

0. curlとgitを予めインストールしておく。

0. 以下のコマンドで、gitにインストールされた「git-bash.exe」を起動する。
  ~~~sh
  W:\node>..\PortableGit\git-bash.exe
  ~~~

0. 「git-bash.exe」で開いた端末上で、以下のコマンドを実行する。
  ~~~sh
  curl -L https://www.npmjs.com/install.sh | sh
  ~~~

0. 「git-bash.exe」の端末を閉じて、コマンドプロンプトの方でnpmのバージョンを確認する。
  ~~~sh
  W:\node>npm -v
  3.9.0
  ~~~

0. 以上です。

参考：[npmの公式サイト][npm.1]


### 注意：以下の方法では、npmのインストールが出来なかった
0. gitを予めインストールしておく。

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

0. 上記のコマンド後、エラーが発生。いろいろと試してみたが、全然インストールできなかった。

## nodeで利用するツールなど
> 2016年5月16日：新規作成

+ ionicおよびcordova
  ~~~sh
  `npm install -g cordova ionic`
  ~~~

+ npm-check-updates
  ~~~sh
  `npm install -g npm-check-updates`
  ~~~

+ npm-check-updates
  ~~~sh
  `npm install -g bower`
  ~~~


## 参考一覧
+ [curlの公式サイト][curl.1]
[curl.1]: https://curl.haxx.se/

+ [gitの公式サイト][git.1]
[git.1]: https://git-scm.com/

+ [node.jsとnpmをポータブルで使う（Windows版）][node.1]
[node.1]: https://webgoto.net/239/

+ [node.jsの公式サイト][node.0]
[node.0]: https://nodejs.org/

+ [[node.js]windows環境にnpmをインストール][npm.1]
[npm.1]: http://ccraft.jp/node-jswindows%E7%92%B0%E5%A2%83%E3%81%ABnpm%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB.html

+ [npmの公式サイト][npm.1]
[npm.1]: https://github.com/npm/npm