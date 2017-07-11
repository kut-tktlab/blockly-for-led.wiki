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

うまくいったら，以下の手順でBlockly-for-ledと接続するためのプログラムをビルドする。

```sh
$ make clean bkyreceiver CFLAGS=-DDEBUG
```

(本来は `make bkyreceiver` だけでよいのだが，ここでは一度 clean して DEBUG オプション付きでビルドし直している。
DEBUGオプション付きでビルドすると mailbox.c や pwmfifo.c が診断メッセージを出力するようになる。)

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

ただし，apt-get でインストールされる Node.js, Npm はバージョンが古いので，以下を行う
(古いままで動かないのかどうかは確かめていない)。

- [Ubuntuに最新のNode.jsを難なくインストールする - Qiita](http://qiita.com/seibe/items/36cef7df85fe2cefa3ea)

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

## blockly-for-led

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
$ ../serial-led-pi/bkykeepfifo           # 名前付きパイプを作成しオープンし続ける
$ sudo ../serial-led-pi/bkyreceiver &    # LED制御プログラムを起動
$ node server.js                         # サーバを起動
```

上記のように，サーバは以下の3プログラムに分かれているので注意。
  - `bkykeepfifo` - [名前付きパイプ](https://ja.wikipedia.org/wiki/名前付きパイプ)を作成してオープン状態を保つ。
  - `bkyreceiver` - server.jsから名前付きパイプ経由で色情報を受け取り，LEDを光らせる。
  - `server.js` - クライアントにHTML/CSS/JSを提供する (HTTPサーバ) & 
socket.ioを使ってクライアントからのプログラム実行要求を受け付ける。

<!--
 (参考: [mkfifoコマンドって使ってますか? - Qiita](http://qiita.com/richmikan@github/items/bb660a58690ac01ec295))。
-->

`bkyreceiver`のデフォルト使用GPIOは#18，LED数は12 (実LED数より多くても問題ない)。
変更する場合は `bkyreceiver` のオプション引数で指定する。`./bkyreceiver -h` を実行すれば説明が出力される。

<!--
`bkykeepfifo`は，所定の名前付きパイプが存在しなければ作成し，そのパイプをオープンし続ける
(実際は，オープン状態を保つ子プロセスを起動し，すぐ復帰する)。
起動された子プロセスは8時間ほどスリープした後，終了する。
-->

何か不都合があると異常終了するので，出力メッセージをよく見ること。
また，`bkyreceiver` や `server.js` は二重起動できないようになっており，以前起動したプロセスが残っていると異常終了する。
(`bkykeepfifo` は一度実行すれば8時間ほどは再実行しなくてよいが，二重に実行しても実害はない。)

### クライアントの起動

適当なコンピュータでWebブラウザを起動し，`http://ラズパイのアドレス:8080/` を開く
(LAN内にラズパイが1台だけなら `http://raspberrypi.local:8080/` でもよい)。

Blockly画面が表示される。
右上の「プログラム例」ボタンを押して適当なサンプルを選び，左上の「Run」ボタンで実行。

  - うまくいかない場合は `server.js` の出力メッセージを確認すること。
  - 安全のため接続元IPアドレスを見て接続可否を決めている。`server.js` 内の `allowedAddress()` を参照。

### 終了方法, その他

クライアントはブラウザウィンドウを閉じればよい。

`server.js`, `bkyreceiver` は，フォアグラウンドプロセスにして Ctrl-C (SIGINT) で止める。`kill`コマンドで止めてもよい。
`bkykeepfifo` は放っておいてよい。

  - `bkyreceiver` 実行中は serial-led-pi の sample.py 等を実行しないこと。`bkyreceiver` の状態がおかしくなる可能性が高い。