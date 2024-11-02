# 2.5 基板の実装
## 2.5.1 完成図
実際に大会で用いた基板の写真は以下のようになる．

<div style="text-align: center;">

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/1.jpg" width="80%"> 

メイン基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/2.jpg" width="80%" > 

メイン基板裏面


<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/3.jpg" width="80%"> 

ハブ基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/4.jpg" width="80%" > 

ハブ基板裏面
</div>

発注して届く基板そのものの写真は以下のようになる．

<div style="text-align: center;">

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/5.jpg" width="80%"> 

メイン基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/6.jpg" width="80%" > 

メイン基板裏面


<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/7.jpg" width="80%"> 

ハブ基板表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/PCB/8.jpg" width="80%" > 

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

順序
- 表面実装のはんだ付け
- 表面のはんだ付け（リフロー推奨）
<div style="text-align: center;">
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/1.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/2.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/3.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/4.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/5.png" width="80%"> 
</div>

- 裏面のはんだ付け
<div style="text-align: center;">
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/1.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/2.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/3.png" width="80%"> 
<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/4.png" width="80%"> 

</div>

- 表面実装以外の素子のはんだ付け

- 脚を切断するもの（実際に基板に装着した時に5㎜程度飛び出ているのを目安にして切断する．）
1. 可変三端子レギュレータ（3つ全て）
2. ポテンショメーター
3. XHコネクタ
4. ピンソケット
5. スピーカー

- センサーを付ける順序を間違えると付けられない場合があるので注意して取り付けること．
- 裏面のコネクタ，ピンヘッダを全て取り付ける（BNO055に関してはセンサーの載っている基板にピンヘッダを取り付ける前に先にメイン基板の方にピンヘッダをはんだ付けすること）．

- 表面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/6.png" width="80%"> 

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_front/7.png" width="80%"> 

- 裏面

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/5.png" width="80%"> 

<img src="https://github.com/NAFT-LinkSpace/Explorer_Kit/wiki/images/2-5/Circuit_back/6.png" width="80%"> 

## 2.5.3 動作確認
