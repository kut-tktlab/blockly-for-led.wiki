# Raspberry Piでblockly-for-ledを動かすまで

- [sstea備忘録: Raspbian(2015-11-21)のLITE版と通常版の違い](http://sstea.blog.jp/raspi/raspbian_jessie.html)

## Git (バージョン管理システム)

Raspbian LiteはGitがないので，入れましょう。
```sh
$ sudo apt-get install git
```

## serial-led-pi

[serial-led-pi](https://github.com/kut-tktlab/serial-led-pi/) が動かないとどうにもならないので，
動くかどうか試してみましょう。

シリアルLEDテープをGPIO #18に接続してRaspberry Piを起動。

```sh
$ cd どこか適当な場所
$ git clone https://github.com/kut-tktlab/serial-led-pi.git
$ cd serial-led-pi
$ make
$ sudo ./sample.py
```

変な色が出力される場合は，音声出力と干渉している可能性が高い (下記の「Audio設定」を参照)。


<!--
## PIXEL (ウィンドウ環境)

Raspbian Liteの場合はウィンドウ環境をインストールする。

- [[GUIDE] Raspbian Lite with PIXEL/LXDE/XFCE/MATE/i3 GUI](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=133691)
  - ヘッドレスで動く状態になっていれば「Part 2 - Bring in the furniture」から始めたらよい。
  - ほかのウィンドウ環境の例も載っているが，とりあえずPIXELでよいでしょう。
  - オプション扱いの LXTerminal は入れた方がよいかも (デフォルトの UXTerm はフォント変えたりするのが面倒)。

再起動するとウィンドウモードで立ち上がる。

キーボード配列が正しく認識されないときは `raspi-config` コマンドで設定。
```sh
$ sudo raspi-config
```
メニューの「5. Internationalisation Options」の中にある。
-->

## raspi-config (OS設定ツール)

Raspbianの設定を変更するのに便利なツール。
下記のように起動し，カーソルキーでメニューを選択して操作。

```sh
$ sudo raspi-config
```

### Audio設定

音声出力先が headphone jack になっていると，PWM装置の取り合いになって serial-led-pi が動かない。
音声出力先を headphone jack 以外にする必要がある。

`raspi-config` コマンドの「9 Advanced Options &gt; A8 Audio」で「2 Force HDMI」を選び，再起動する。

- 参考: [Audio configuration - Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/configuration/audio-config.md)

### コンソール (非GUI) モードにするとき

LED制御の際の負荷を減らすため，非GUIモードにした方がよいかも知れない。

`raspi-config` コマンドの「3 Boot Options」で「B1 Console」を選び，再起動する。

## Node.js & Npm (JavaScript環境)

- https://nodejs.org/ja/

Node.js は，ブラウザから取り外された，単体で動くJavaScript実行機械。
Npm は Node.js のためのパッケージマネージャ。

<!--
hello.js:
```js
console.log('hello, world');
```
実行:
```sh
$ node hello.js
hello, world
```
-->

Raspbian Liteには Node.js & Npm がないので，入れましょう。
```sh
$ sudo apt-get install nodejs npm
```

ただし，apt-get でインストールされる Node.js, Npm (Raspbian Fullに入っているものも同様)
はバージョンが古いので，以下を行う。

- [Ubuntuに最新のNode.jsを難なくインストールする - Qiita](http://qiita.com/seibe/items/36cef7df85fe2cefa3ea)

さらに，Node.js用アドオンをビルドするためのツール [node-gyp](https://github.com/nodejs/node-gyp/) をインストールする。

```sh
$ sudo npm install -g node-gyp
```

<!--
## Electron (JavaScriptアプリエンジン)

- https://electron.atom.io

JavaScript + HTML + CSS でアプリケーションを制作するためのシステム。
[Atom](https://atom.io) (エディタ) とかアプリ版Slackとかに使われている。

仕組み的には
Node.js + [Chromium](https://www.chromium.org/Home) (ブラウザ)。

グローバルインストール (/usr/local へのインストール)
をするためには sudo が必要で，かつ下記のオプションを付けないと失敗する。  
5分くらいかかる & 進捗が表示されないので注意。

```sh
$ sudo npm install -g electron --unsafe-perm=true --allow-root
```
- 参考: [Installing globally on darwin fails with EACCESS #48](https://github.com/electron-userland/electron-prebuilt/issues/48)

さらに，以下のライブラリをインストールしないと，実行時にエラーになる (`apt-get install chromium-browser`でもよいかも知れない)。
```sh
$ sudo apt-get install libnss3 libxss1
```
-->

## serial-led-pi + Node.js

Node.jsからserial-led-piを使うためのアドオンをビルドする。

```sh
$ cd どこか/serial-led-pi
$ node-gyp configure build
```

以下を実行すると動作確認できる。

```sh
$ sudo node addon-test.js        # LED 0番が1秒点灯
```

## blockly-for-led

### インストール
git clone する。
`npm install` を実行して追加ライブラリをインストールする
(package.json ファイルに書かれているライブラリがインストールされる)。

```sh
$ cd どこか
$ git clone https://github.com/kut-tktlab/blockly-for-led.git
$ cd blockly-for-led
$ npm install               # socket.ioをインストール (1分程度かかる)
```

### サーバの起動

```sh
$ sudo node server.js
```

serial-led-pi のディレクトリが `../serial-led-pi/` に見える位置にないとエラーになる。
その他，何か不都合があると異常終了するので，出力メッセージをよく見ること。

`server.js` は以下の機能を持つ。
  - クライアントにHTML / CSS / JSを提供するHTTPサーバ機能
  - socket.ioを使ってクライアントからのプログラム実行要求を受け付ける機能
  - serialledアドオンを呼び出してLEDを点灯させる機能

`server.js`のデフォルト使用GPIOは#18，LED数は12 (実LED数より多くても問題ない)。
変更したい場合はプログラム冒頭の定数を変更すること。

終了したい場合は Ctrl-C キー (SIGINT) を押せばよい。`kill`コマンドで終了させてもよい。

<!--
 (参考: [mkfifoコマンドって使ってますか? - Qiita](http://qiita.com/richmikan@github/items/bb660a58690ac01ec295))。
-->

### クライアントの起動

適当なコンピュータでWebブラウザを起動し，`http://ラズパイのアドレス:8080/` を開く
(LAN内にラズパイが1台だけなら `http://raspberrypi.local:8080/` でもよい)。

Blockly画面が表示される。
右上の「プログラム例」ボタンを押して適当なサンプルを選び，左上の「Run」ボタンで実行。

  - うまくいかない場合は `server.js` の出力メッセージを確認すること。
  - 安全のため接続元IPアドレスを見て接続可否を決めている。`server.js` 内の `allowedAddress()` を参照。
  - 右側にLEDシミュレータが表示される場合，socket.ioが正しくロードされていない。
`node_modules/socket.io-client/` が存在しない場合，socket.ioのインストールがうまくいっていない。

### 補足

  - 「Stop」ボタンを押してから実際に停止するまでに少し間が空くことがある。
特に，「○ミリ秒待つ」の途中では停止しないので，「1000ミリ秒待つ」を使うプログラムは最長で約1秒待たされる。
  - 「○ミリ秒待つ」は setTimeout を使って実装しており，待ち時間の長さはさほど正確ではないと考えた方がよい
(おそらく0ミリ秒と書いても10ミリ秒と書いても同じ結果)。
  - プログラム実行中にサーバが停止すると，クライアントは「実行中」状態から復帰しなくなる
(サーバから「停止した」というメッセージが届かないと「実行中」状態のままになる)。
この場合は，サーバを再起動し，クライアントで再読込を実行するとよい。