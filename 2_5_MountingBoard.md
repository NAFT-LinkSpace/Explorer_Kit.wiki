# 2.5 基板の実装
## 2.5.1 完成図
実際に大会で用いた基板の写真は以下のようになる．

<div style="text-align: center;">

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/1.jpg" width="60%"> 

メイン基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/2.jpg" width="60%" > 

メイン基板裏面


<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/3.jpg" width="60%"> 

ハブ基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/4.jpg" width="60%" > 

ハブ基板裏面
</div>

発注して届く基板そのものの写真は以下のようになる．

<div style="text-align: center;">

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/5.jpg" width="40%"> 

メイン基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/6.jpg" width="40%" > 

メイン基板裏面


<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/7.jpg" width="40%"> 

ハブ基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/8.jpg" width="40%" > 

ハブ基板裏面
</div>


## 2.5.2 はんだ付け

### はんだ付け
用意するもの
- はんだごて（温調機能・静電気対策のあるステーションはんだごての使用がおススメ）
- はんだ
- フラックス
- はんだ除去用具
- ホットプレート（必要に応じて）
- ペーストはんだ（必要に応じて）

### 順序
### 表面実装のはんだ付け
- 表面のはんだ付け（リフロー推奨）
<div style="text-align: center;">
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/1.png" width="80%"> 

LED（赤がRGB，黄がチップ）

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/2.png" width="80%"> 

ダイオード

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/3.png" width="80%"> 

コンデンサ（赤が0.1µF，黄が1µF，青が10µF）

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/4.png" width="80%"> 

抵抗（赤が100Ω，黄が1kΩ，青が10kΩ）

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/5.png" width="80%"> 

その他（BME280，3端子レギュレータ）
</div>

- 裏面のはんだ付け
<div style="text-align: center;">
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/1.png" width="80%"> 

モータードライバ，MOSFET，ADコンバーター，ブザー

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/2.png" width="80%"> 

ダイオード，ヒューズ

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/3.png" width="80%"> 

抵抗（赤が100Ω，黄が1kΩ，青が10kΩ）

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/4.png" width="80%"> 

コンデンサ（赤が0.1µF，黄が1µF，青が10µF，緑が100µF）

</div>

### 表面実装以外の素子のはんだ付け

- 脚を切断するもの（実際に基板に装着した時に5㎜程度飛び出ているのを目安にして切断する．）
1. 可変3端子レギュレータ（3つ全て．さらに脚も事前に曲げておく）
2. 可変抵抗
3. XHコネクタ
4. ピンソケット
5. スピーカー

- センサーを付ける順序を間違えると付けられない場合があるので以下のことに注意して取り付けること．
- 裏面のコネクタ，ピンヘッダを全て取り付ける（BNO055に関してはセンサーの載っている基板にピンヘッダを取り付ける前に先にメイン基板の方にピンヘッダをはんだ付けすること）．
- 裏面のBNO055のブレイクアウト基板のはんだ付け以外が終わったら表面のはんだ付けを行う．可変3端子レギュレータに関しては脚を曲げてからはんだ付けすること．

- 表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/6.png" width="80%"> 

可変3端子レギュレーター，可変抵抗，スイッチ

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/7.png" width="80%"> 

ピンヘッダー

- 裏面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/5.png" width="80%"> 

XHコネクタ

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/6.png" width="80%"> 

ピンヘッダー

## 圧着
- 銅線の被膜を取る（だいたい2~3 mm程度，5 mm程度取って半分に折り曲げて圧着するのもあり．）
- 圧着ペンチの2.5mm程度の部分にコンタクトピンをはめる．
- ゆっくり握ってかしめる．一つのコンタクトピンに対して圧着部分は二か所で銅線と被覆それぞれ噛むように圧着する．
- コンタクトピンを押さえながら銅線を軽く引っ張って，抜けないことを確認する．
- ハウジングに入れる順序の確認
1. 銅線の色を分けることをおすすめする
2.  GND→黒，電源→赤，信号線はお好みの色で

- モーターの対応関係

    [商品ページの図](https://www.dfrobot.com/product-1619.html)をもとにコネクタを作ること．基板上の配置では左右は関係ないため，同じになるように作ればよい


## 2.5.3 動作確認

### 電源系統の確認

- テスターを用いて確認する．また，確認作業の行程を進める度に高温や煙などの異常が発生していないことを確認すること．
- リポバッテリーと製作した基板のみを接続する．
- スイッチを切った状態で4GPiに接続するXHコネクタの電圧を測定し，0Vであることを確認する．
- スイッチを入れると同時にLEDが点灯し，電圧が12V前後であることを確認する．
- モーター，サーボへの電源供給には可変三端子レギュレータ―を使用している．初期段階では定格の電圧ではないため，テスターで出力部分の電圧を測りながら半固定ボリュームのつまみを回し，電圧値を調節する必要がある．（モーターの出力は6V，サーボの出力は5V程度に調節）実際の写真は以下のようになっているが，基板やモーターの個体差があるので参考程度にすること．

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/9.jpg" width="40%"> 



### センサーの確認

#### ● アプリでの確認

次の動画にてアプリでのセンサ確認方法を紹介している．

<iframe width="560" height="315" src="https://www.youtube.com/embed/xZFbZnBOYFw?si=PqLA94yetUoULr2A" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### ● pythonでの確認
    
VSCodeでRemote SSHを用いて確認を行う．

基本的な動作としては、確認したいセンサのファイルを開く．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Sensor_Check/1.png)

右上の実行マーク（三角形）をクリックして実行する．

すると，下のログにセンサ値等が表示される．

![画像だよ](https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Sensor_Check/2.png)

|センサ|pythonファイル|表示|
|:-:|:-:|:-:|
|battery (ADC)|battery.py|変換された電圧値が表示される|
|bme280|bme280.py|気圧、温度、湿度が表示される|
|bno055|bno055.py|9軸センサの値が表示される|
|buzzer|buzzer.py|メリーさんの羊が流れる|
|camera|-|なし|
|display|display.py|Hello World!がディスプレイに表示される|
|fan|fan.py|ファンが回転を停止し、5秒後に回転を再開|
|gps|gps.py|GPSからきたメッセージと変換値を表示|
|led|-|なし|
|motor|motor.py|3秒間前進、1秒間停止、3秒間後進、停止|
|servo|servo.py|絶対角度60度になって1秒停止、絶対角度-60度になって1秒停止を5回繰り返す|