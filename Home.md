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


