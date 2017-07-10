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

### コンソール (非GUI) モードにするとき

LED制御の際の負荷を減らすため，非GUIモードにした方がよいかも知れない。

`raspi-config` コマンドの「3 Boot Options」で「B1 Console」を選ぶ。

### Audio設定

音声出力先が headphone jack になっていると，PWM装置の取り合いになって serial-led-pi が動かない。
音声出力先を headphone jack 以外にする必要がある。

`raspi-config` コマンドの「9 Advanced Options &gt; A8 Audio」で「2 Force HDMI」を選び，再起動する。

- 参考: [Audio configuration - Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/configuration/audio-config.md)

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
