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

Visual Studio Codeのインストーラを次のリンクからダウンロードします．
https://code.visualstudio.com/Download

次の画像のようにダウンロードが完了したらインストーラを開きます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/1.png)

インストーラを起動したらVisual Studio Codeのインストールの準備を行います．
使用許諾契約書をお読みいただき，同意します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/2.png)

次に，インストール先の指定を行います．

特に希望が無ければそのまま「次へ」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/3.png)

スタートメニューフォルダーの指定を行います．

特に希望が無ければそのまま「次へ」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/4.png)

追加タスクの選択を行います．

特に希望が無ければ画像のように設定して「次へ」

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/5.png)

インストールの準備が終わると、確認画面に移ります．
問題がなければインストールを開始してください．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/6.png)

インストール中...

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/7.png)

インストールが終わったら，「Visual Studio Codeを実行する」にチェックを入れ，インストールを完了します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/8.png)

次のような画面が開いたらインストール成功です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_Install/9.png)

### (2) Visual Studio Codeの日本語化

次に，Visual Studio Codeの日本語化を行います．

> [!NOTE]
> Visual Studio Codeの日本語化はしなくても問題ありません．

左にあるExtensionsのアイコンをクリックし，検索欄に「Japanese Language Pack」を入力します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/1.png)

検索結果に表示された「Japanese Language Pack for Visual Studio Code」の「Install」をクリックします．

次の画像のように「Uninstall」のボタンが表示されたらインストールが完了した合図です．

右下に「Change Language and Restart」のボタンが表示されるので，これをクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/2.png)

すると，Visual Studio Codeが自動的に再起動され，Visual Studio Codeが日本語化されて表示されます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VSCode_JP/3.png)

### (3) Visual Studio CodeのRemoteSSH設定

次に，(2)と同様の手順で「拡張機能(Extension)」のアイコンをクリックして，検索欄に「Remote SSH」と入力します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/1.png)

検索結果に表示された「Remote - SSH」の「インストール」をクリックします．

次の画像のように「アンインストール」のボタンが表示されたらインストールが完了した合図です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/2.png)

一番左の「リモートエクスプローラー」のアイコンをクリックし，左のタブにある「SSH」の歯車アイコン「SSH 構成ファイルを開く」をクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/3.png)

すると，画面上部に次の画像のような表示があるので，そのまま一番上を選択します．（ENTERキーでも可）

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/4.png)

すると，次のようにRemote SSHのconfigを設定できるファイルの編集画面に飛びます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/5.png)

次のように書き換えます．

```
Host RaspberryPi4
    HostName raspberrypi.local
    User <2.8.3で設定したユーザー名>
```

> [!IMPORTANT]
> HostNameはRaspberry PiのIPアドレスです．基本的には「raspberrypi.local」で接続できますが，うまく行かないときはここをRaspberry Piの実際のIPアドレスに変えてみてください．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/6.png)

書き換えたら，上のバーの「ファイル」から「保存」を選択し，configの保存を行います．

Ctrl + S でも可能です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/7.png)

次の画像のように，configの右にあった「●」が消えていれば保存ができている証です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/8.png)

次に，Remote SSHの再読み込みを行います．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/9.png)

左のタブにある「リモート（トンネル/SSH）」の右にある再読み込みボタンをクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/10.png)

すると，左のタブに「RaspberryPi4」が表示されます．

右矢印のアイコン「現在のウィンドウで接続...」をクリックして，Raspberry Piに接続できます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/11.png)

> [!WARNING]
> 過去に接続できたが，再度設定したら接続できなくなったときは，次の手順で再度接続してみてください．

まず，次の画像のようにconfig上で右クリックし，「エクスプローラーで表示する」を選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/12.png)

すると，次の画像のようにエクスプローラーが表示されます．

「known_hosts」と「known_hosts.old」を削除して，再度接続しなおすと接続できることがあります．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/RemoteSSH_Setting/13.png)

### (4) Visual Studio CodeのSSH接続

Raspberry PiにSSH接続しようとすると，次のような表示があります．

そのまま続行します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/1.png)

次に，2.8.3で設定したパスワードを入力して「ENTER」キーを押します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/2.png)

左下の表示が「SSH: RaspberryPi4」になれば成功です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SSH_Connect/3.png)

### (5) Visual Studio CodeでVNC準備

Visual Studio Codeでターミナルを表示します．

次の画像のように上の「表示」＞「ターミナル」から起動します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/1.png)

下部に表示されたターミナルに次のコマンドを打ちます．

```
sudo raspi-config
```

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/2.png)

すると，Raspberry Pi Software Configuration Toolが表示されます．

この画面では上下キーで選択している項目を変更することができ，ENTERキーで決定できます．

まず，3番のInterface Optionsを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/3.png)

2番目のVNCを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/4.png)

Would you like the VNC Server to be enabled? と表示されたら「Yes」を選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/5.png)

次のような表示がされたら，Raspberry Pi側でのVNCの有効化は成功です！

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/6.png)

Finishを選択して終了します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Setting/7.png)

### (6) Real VNCのインストール

次に，VNCソフトウェアのインストールを行います．

次のリンクからReal VNCのインストーラをダウンロードします．

https://www.realvnc.com/en/connect/download/viewer/windows/

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/1.png)

ダウンロードできたら起動します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/2.png)

言語はご自由に設定してください．

今回は英語で設定します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/3.png)

インストールの準備が始まります．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/4.png)

利用規約を読んで，「I accept the terms in t he License Agreement」にチェックを入れて，次に行きます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/5.png)

デスクトップのアイコンを作るかを設定します．

特に希望がなければこのまま次へ行きます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/6.png)

インストールを開始します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/7.png)

インストールが終わったら，そのままインストーラを終了します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/8.png)

次に，先ほどインストールしたRealVNC Viewerを起動します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/9.png)

起動したら，サインインを要求されますが，「Sign in to get started」をクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/10.png)

サインイン画面が表示されたらCancelを押して，サインインしません．

今回は基本的にサインインはしなくても問題なく動作します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/11.png)

新しい接続を作成します．

左上の「File」＞「New connection...」をクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/21.png)

次の画面のように設定します．設定ができたら「OK」を押します．

> [!IMPORTANT]
> VNC ServerはRaspberry PiのIPアドレスです．基本的には「raspberrypi.local」で接続できますが，うまく行かないときはここをRaspberry Piの実際のIPアドレスに変えてみてください．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/22.png)

正しく設定できると，次のようなディスプレイのアイコンが表示されるので，ダブルクリックして接続を開始します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/23.png)

初めて接続すると，次の表示が出ますが，「Continue」を選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/24.png)

2.8.3で設定したユーザー名とパスワードを入力します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/25.png)

これからも同じパソコンでログインし続ける場合は，「Remember password」にチェックを入れると今度入れる必要がなくなります．

入力が終わったら，「OK」をクリックして進みます．
すると，Raspberry Piの画面が表示されます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/VNC_Install/26.png)

## 2.8.5 GitHubのコードを複製する

次にExplorer KitのGitHubからコードを複製します．

必ずSSHの接続が完了した状態で以下の動作は行ってください．

Visual Studio Codeの左の「ソース管理」のアイコンから「Clone Repository」を選択し，次のURLを入力し，ENTERを押します．
```
https://github.com/NAFT-LinkSpace/Explorer_Kit.git
```

> [!WARNING]
> パソコンにGitがインストールされていない場合は「Clone Repository」が表示されません．インストールすると表示されます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/1.png)

Raspberry Piのどのディレクトリにコードを複製するかが聞かれるので，Desktopを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/2.png)

選択出来たらそのまま「OK」をクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/3.png)

次のような確認画面が表示されるので，「開く」をクリックします．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/4.png)

ファイルの作成者を信頼します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/GitHub_Clone/5.png)

複製したコードを一部編集します．

|ファイル名|編集内容|
|:-:|:-:|
|code_raspberrypi4/makefile/raspberrypi.service|"naft"を2.8.3で設定したユーザー名に変更|
|code_raspberrypi4/led.py|"naft"を2.8.3で設定したユーザー名に変更|

## 2.8.6 ライブラリのインストール

次に，複製したコードを実行する準備として，ライブラリのインストールを行います．
ターミナルを起動して，次のコマンドを打ちます．

### (1) カメラのライブラリインストール

```
sudo apt install cmake libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-tools libgtk2.0-dev  gstreamer1.0-plugins-bad gstreamer1.0-plugins-good
```

```
unzip 4.2.0.zip
```

```
cd opencv-4.2.0
```

```
mkdir build && cd build
```

```
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_PYTHON_EXAMPLES=ON -D INSTALL_C_EXAMPLES=ON -D　PYTHON_EXECUTABLE=/usr/bin/python3 -D BUILD_EXAMPLES=ON -D WITH_GTK=ON -D WITH_GSTREAMER=ON -D WITH_FFMPEG=OFF -D WITH_QT=OFF ..
```

```
make -j4
```

### (2) 各種ライブラリインストール

```
sudo apt-get install -y gstreamer1.0-tools gstreamer1.0-plugins gstreamer1.0-libcamera
```

```
sudo apt-get install -y v4l2loopback-dkms
```

```
sudo pip install --break-system-packages -r code_raspberrypi4/requirements.txt
```

```
sudo apt install chromium-chromedriver
```

```
sudo apt update
```

```
sudo apt full-upgrade
```

```
chmod 777 ./code_raspberrypi4/init.sh
```

```
./code_raspberrypi4/init.sh
```

### (3) I2CとSerial通信の有効化

```
sudo raspi-config
```

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/1.png)

3番のInterface Optionsを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/2.png)

5番目のI2Cを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/3.png)

Yesを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/4.png)

Okを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/5.png)

3番のInterface Optionsを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/6.png)

5番目のSerial Portを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/7.png)

Would you like a login shell to be accessible over serial? が表示されたら， Noを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/8.png)

Would you like the serial port hardware to be enabled? が表示されたら， Yesを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/9.png)

Okを選択します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/10.png)

Finishを選択して終了します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/11.png)

再起動を行い，設定を反映させます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/Library_Install/12.png)

再起動が終わると，プログラムは自動的に実行されます．

しかし，まだSkyWayの設定が終わっていないため，正常に動作しません．

### (4) 4GPiの準備

次のリンクの4GPiの構築方法を参照してください．

https://kobore.net/4GPi.mm.html

## 2.8.7 SkyWayの設定

次のリンクからアプリ-Raspberry Pi間通信で使用するSkyWayの初期設定を開始します．

https://skyway.ntt.com/ja/

右上の「ログイン」をクリック．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/1.png)

「アカウントをお持ちでない方はこちら」をクリック．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/2.png)

メールアドレスとパスワードを設定して，利用規約に同意し，登録します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/3.png)

すると，仮登録が完了し，設定したメールアドレスにメールが届きます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/4.png)

届いたメール内にあるリンクに飛びます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/5.png)

アカウントの登録が完了したので，「ログイン画面へ」からログインを行います．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/6.png)

先ほど設定したメールアドレスとパスワードを入力し，「ログイン」します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/7.png)

ポップアップに従い，新しいプロジェクトを作成します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/8.png)

プロジェクト名はご自由に設定してください．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/9.png)

ポップアップに従い，アプリケーションを作成します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/10.png)

アプリケーション名はご自由に設定してください．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/11.png)

ここで表示されたアプリケーションIDとシークレットキーをメモしておきます．

3.2で使用します．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-8/SkyWay/12.png)



