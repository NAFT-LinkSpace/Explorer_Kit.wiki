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

### (1) Visual Studio Codeのインストール

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/7.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/8.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/9.png)

### (2) Visual Studio Codeの日本語化

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/3.png)

### (3) Visual Studio CodeのRemoteSSH設定

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/7.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/8.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/9.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/10.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/11.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/12.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/13.png)

### (4) Visual Studio CodeのSSH接続

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/3.png)

### (5) Visual Studio CodeでVNC準備

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/7.png)

### (6) Real VNCのインストール

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/7.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/8.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/9.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/10.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/11.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/12.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/13.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/14.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/15.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/16.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/17.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/18.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/19.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/20.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/21.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/22.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/23.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/24.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/25.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/26.png)

## 2.8.5 GitHubのコードを複製する

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/5.png)

## 2.8.6 ライブラリのインストール

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/7.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/8.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/9.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/10.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/11.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/12.png)

## 2.8.7 SkyWayの設定

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/1.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/2.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/3.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/4.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/5.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/6.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/7.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/8.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/9.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/10.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/11.png)

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/12.png)



