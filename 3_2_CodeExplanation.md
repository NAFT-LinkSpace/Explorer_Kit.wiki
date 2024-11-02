# 3.2 コード説明

## 3.2.1 コードの初期設定（SkyWayの設定）

Visual Studio CodeでSSH接続が完了した状態で，次のファイルを開きます．

```
code_raspberrypi4/sub/static/index.js
```

次の画像の赤い枠で囲まれた場所に2.8でメモしたSkyWayのアプリケーションIDとシークレットキーを書きます．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/3-2/Code_Intro/1.png)


## 3.2.2 コードのファイル構成

### ☆code_raspberrypi4

#### ● init.sh

プログラムの環境構築の際に実行するファイル

#### ● makefileフォルダ

プログラムの環境構築で必要なファイルがまとめられたフォルダ

#### ● requirements.txt

プログラムの環境構築の際に導入するライブラリの名前がまとめられたファイル

#### ● logフォルダ

プログラム実行時に出力されるログを記録したファイルが置かれるフォルダ

#### ● main.py

メインプログラムファイル

このプログラムがアプリ起動時に自動的に実行される

#### ● subフォルダ

|ファイル名|用途|
|:-:|:-:|
|_flask.py|アプリとの通信に使用するウェブサーバ|
|battery.py|バッテリーの電圧値取得（ADC）|
|bme280.py|温湿度センサデータ取得|
|bno055.py|9軸センサデータ取得|
|browser.py|ブラウザ操作・管理|
|buzzer.py|ブザーの管理|
|camera.py|カメラの管理・画像認識|
|cpu.py|CPU関連のデータ取得|
|display.py|ディスプレイ操作|
|encoder.py|モータエンコーダ取得|
|fan.py|ファン操作|
|gps.py|GPSデータ取得|
|led.py|LED操作|
|led_sudo.py|LED手動操作|
|motor.py|モータ操作|
|servo.py|サーボ操作|
|static/index.js|ウェブのプログラム|
|static/video_settings.json|カメラの画質設定等|
|templates/flask.js|ウェブの通信プログラム|
|templates/index.html|ウェブのレイアウトコード|

## 3.2.3 プログラムの流れ

### Raspberry Pi 起動
main.pyを自動的に開始

### メインスレッド
～プログラムスタート～
<br>・logの初期化
<br>・センサ等初期化
<br>・カメラ初期化・起動
<br>・SkyWay通信用webサーバ起動
<br>・ブラウザ起動
<br>・インターネット確認
<br>・SkyWay通信用web開く
<br>・GPS受信処理設定
<br>～ループ処理～
<br>・各センサのデータ取得
<br>・CPUの温度に応じてファンonoff
<br>・ログに各センサデータ出力
<br>・送信キューに各センサデータまとめを送る

## サブスレッド
～ループ処理2～（_flask.py）
<br>（ラズパイからデータを送る処理）
<br>・送信キューにデータが入っていたら最初のデータを送る

## イベント
～受信イベント～
<br>（アプリからデータが来た時｜非同期処理）
<br>・受信したデータをそのまま送信キューに送り返す
<br>・受信したデータの判別
<br>・受信したデータを登録されているコマンドと照らし合わせて、コマンドの処理を実行

## 3.2.4 登録されているコマンド

アプリで実行することができるコマンドについて紹介します．

※引数が複数の時はカンマで区切る
```
<コマンド> <引数1>,<引数2>,...,<引数n>
```

使い方の例（左のモータの出力を0.3, 右のモータの出力を0.4とする）

```
bothMotor 0.3,0.4
```

|コマンド|引数|処理|
|:-:|:-:|:-:|
|ConnectionCheckPing|-|定期確認(基本手動では使わない)|
|restart|-|プログラムだけ再起動|
|reboot|-|Raspberry Pi再起動|
|getGPScon|-|GPSのデータを定期的に受信|
|getGPSraw|-|GPSの生データを定期的に受信|
|onGPSran|-|緯度経度情報の乱数モードON|
|offGPSran|-|緯度経度情報の乱数モードOFF|
|stopGPS|-|GPSの定期的なデータ受信を終了|
|ping|-|pongが返ってくる|
|leftMotor|power (Float)|左モータの出力(0.0~1.0)を決める|
|rightMotor|power (Float)|右モータの出力(0.0~1.0)を決める|
|bothMotor|left_power (Float), right_power (Float)|両方のモータの出力(0.0~100.0)をそれぞれ決める|
|servo|angle (Float)|サーボの角度(-90.0~90.0)を決める|
|buzzer|freq (Float)|ブザーの周波数を決め，鳴らす|
|updateVS|height (int), width (int),<br> frame_rate (int), isAvailable (int)|アプリに送る動画の高さ[px]，横幅[px]，<br>FPS，有効(1)/無効(0)を決める|
|led|n (int),r (int),g (int),b (int)|n番目のLEDの色(r,g,b)を決める|
|onFan|-|ファンをONにする|
|offFan|-|ファンをOFFにする|
|autoFan|-|ファンを自動制御モードにする(デフォルト)|

## 3.2.5 新しいコマンドの作成方法

受信したコマンドの判別処理はmain.pyの下部で行われています．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/3-2/Command_Register/1.png)

onFan，offFan，autoFanと同じようにelif文で判別処理を続けて書けばオリジナルのコマンドを作成することができます．

なお，上書き保存後にRaspberry Piかプログラムの再起動が必要です．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/3-2/Command_Register/2.png)

