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

        GND  → SWDIO

        PIN24 → SWDIO

        PIN25 → SWCLK


クローンしたgame-and-watch-backupの直下に移動、以下のコマンドを順番に実施する（指示を従って実施）

        ./1_sanity_check.sh 
        ./2_backup_flash.sh rpi
        ./3_backup_internal_flash.sh rpi
        ./4_unlock_device.sh rpi
        ./5_restore.sh rpi

■retro-goエミュレータをG&Wに書き込み

元々G&WのSPI FLASHメモリは1MBしかなく、NintendoのデフォルトのROMは大分１MBを占める。

他のNESゲームをインストールするなら、別のエミュレータをインストールする必要がある。

ここでretro-goというエミュレータを利用する。

このエミュレータは毎回ゲーム追加する時に、再ビルドする必要がある。エミュレータをビルドする時に、Raspberry pi(ARM CPU)向けのarm-none-eabi-gccコンパイルをインストールする必要がある。

自分は以下のレポジトリを参考した。

https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases/

以下のように、事前にARM向けのprebuilt版があるので、そのまま利用する。

[xpack-arm-none-eabi-gcc-10.2.1-1.1-linux-arm.tar.gz](https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases/download/v10.2.1-1.1/xpack-arm-none-eabi-gcc-10.2.1-1.1-linux-arm.tar.gz)

raspberry pi上、prebuilt版をダウンロードして、ファイルを展開する。展開したフォルダーに移動

環境を設定

        nano ~/.bashrc
        export PATH="/home/pi/work/arm-none-eabi-gcc/xpack-arm-none-eabi-gcc-10.2.1-1.1/bin:$PATH"
        source ~/.bashrc

retro-goリポジトリに移動、以下のコマンドを実行する。

ゲームのromを　'~/game-and-watch-retro-go/roms/'に格納しておく

        cd game-and-watch-retro-go/
        export ADAPTER=rpi (必ず毎回実行してください)
        python3 -m pip install -r requirements.txt
        make flash
        
又は再ビルドの場合は一回cleanする必要がある。

        make clean
        make flash

そうすると、ビルドされたROMを自動に圧縮してG&Wにアップロードする。

１MBのSPI_FLASHのメモリの場合は大体１３個のNESゲームROMが格納可能である。

