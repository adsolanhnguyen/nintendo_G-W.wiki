任天堂Game＆WatchのSuper Mario Brosにアンロックと新しいゲームに追加する方法について説明する。
以下の２つソースを参考した。

１）デバイスの内部ROMと外部ROMのバックアップとロック解除方法

https://github.com/ghidraninja/game-and-watch-backup

２）Retro-goというシミュレーションをデバイスにインストールする方法

https://github.com/kbeckmann/game-and-watch-retro-go

■デバイスの準備

・１のレポジトリに記載されているように、Debugger ST-LINK V2 又は J-LINKなどを利用する可能ですが、色々なデバイスを買う必要があるため、
今回、利用するデバイスをRaspberry Pi３B+ボードにする。意外に上手く実施できるのと、誰でも手に入れるためである。

・まだアンロックしていないGame＆Watch Mario Bros バージョン

・電線３本

■環境の準備

① OpenOCDをインストール

以下のOpenOCDのHPから最新のバージョンをダウンロードする。ここで動作確認したのはOpenOCD 0.11.0である。

https://sourceforge.net/projects/openocd/

任意パスに　OpenOCDを展開し、フォルダーの中に移動

        tar jxvf openocd-0.11.0.tar.gz
        cd openocd-0.11.0/

必要なpackageをインストール

        sudo apt-get install binutils-arm-none-eabi python3 libhidapi-hidraw0 libftdi1 libftdi1-2
        sudo apt-get install git autoconf libtool make pkg-config libusb-1.0-0 libusb-1.0-0-dev

configを設定、インストール

        ./configure --enable-sysfsgpio --enable-bcm2835gpio
        make
        sudo make install

raspberry pi B3+ はbcm2837チップ利用するが、GPIOの配置はほとんど同じなので、`--enable-bcm2835gpio`を設定するのは問題ない。

② GAME&WATCHの既存firmwareとROMをバックアップし、ROMのロック解除する

以下のレポジトリをクローン

https://github.com/ghidraninja/game-and-watch-backup

raspberry pi GPIOからGAME＆WATCHに繋がる図は以下である。

![connect_rap2gw](https://user-images.githubusercontent.com/47096476/132734528-09432f76-5515-4836-a114-208f745cc294.png)

GPIO  : G&W

GND.  → SWDIO
PIN24 → SWDIO
PIN25 → SWCLK