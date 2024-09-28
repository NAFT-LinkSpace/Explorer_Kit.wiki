# 2.8 開発環境構築
## 2.8.1 前提

|ソフトやOS|バージョン|
|:-:|:-:|
|PC|Windows 11|
|Raspberry Pi Imager|v1.8.5|
|Visual Studio Code|1.91.0|

## 2.8.2 準備

### 必要なもの
- Raspberry Pi 4 (単体)
- micro SD カード
- Raspberry Pi 4 への給電器
- Windows PC (ネット接続済)
- Wifi (モバイルホットスポットでも可)

### あると役立つもの
- micro HDMI - HDMI ケーブル
- モニター (HDMI接続可)
- キーボード
- マウス

### Wifiの確認
ネット接続可能なWifiをご準備ください．
パソコンをモバイルホットスポットとしたWifiでも可能です．

## 2.8.3 OSのインストール

Raspberry Pi Imagerを次のリンクからパソコンにダウンロードします．
https://www.raspberrypi.com/software/

ダウンロードが完了したら，起動しインストールを行います．
次のようにデバイスとOSを設定して「次へ」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/1.png)

すると，次のようなウィンドウが出るので「設定を編集する」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/2.png)

上部「一般」のタブで「ユーザー名とパスワードを設定する」にチェックを入れ，ユーザー名とパスワードを入力．
> [!IMPORTANT]
> この時に設定したユーザー名とパスワードは必ず控えておいてください！

次に，「Wi-Fiを設定する」にチェックを入れ，SSIDとパスワード及びWifiを使う国を入力．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/3.png)

上部「サービス」のタブで「SSHを有効化する」にチェックを入れ，「パスワード認証を使う」を選択．
選択したら，「保存」をクリック．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/4.png)

「はい」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/5.png)

「はい」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/6.png)

すると，書き込みが開始されます！

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/7.png)

終わったら、次のような画面が表示されます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/8.png)

そのままmicroSDカードを取り出して、ラズパイにmicroSDを入れます．
入れたら、ラズパイ給電して起動．
ラズパイがWi-Fiに接続するまで待ちます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/9.png)

最初は2分半ほどで接続します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/OS_Install/10.png)

## 2.8.4 リモート接続

## 2.8.5 GitHubのコードを複製する

## 2.8.6 ライブラリのインストール

## 2.8.7 SkyWayの設定

