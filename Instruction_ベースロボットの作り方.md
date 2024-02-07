# Instruction/ベースロボットの作り方

This base-robot has 3 different mode: 
- drive mode
- tilty mode
- 2motor mode

In this instruction, we are going to try all modes.

## Drive mode:
### 1. Change modes
Edit `platformio.ini` as the following pictures (you can comment out script by putting ";" to top of the sentence)
[comment out](https://www.w3schools.io/file/ini-comments-syntax/)
；を文頭につけるとでコメントアウトができる（緑で書かれているのがコメントアウトされた部分）
白地の部分が有効なので、Driveモードにをアンコメントアウト（有効）する。
https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive.png
![drive mode](https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive.png)

### 2. Upload the code to the device
1. Upload platformio data to the devise by hitting the upload button (allow at the bottom "->")
下記の右矢印のボタン（※６）を押し、編集したファイルをデバイスに書き込む（アップロードする)
![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image3.png)  

下記のように表示されれば書き込み完了
![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png)  


### 2. Build Filesystem image
Ant icon -> Platform -> Built Filesystem Image
Filesystem imageをビルドする。「蟻アイコン（※２大きいほう）」→　「Platform」→「Build Filesystem Image」

下記のように表示されれば書き込み完了。
![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png)  


### 3. Upload Filesystem image
Ant icon -> Platform -> Built Filesystem Image. 
Filesystem imageをアップロードする。「蟻アイコン（※２大きいほう）」→　「Platform」→「Upload Filesystem Image」
※必ずVisual Studio Code の右下に下記のMonitor（※７）が開いていないことを確認する。開いていた場合はカーソルをMonitorの文字の上にもっていって、ゴミ箱マークを押して消してからアップロードを行う。![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image9.png)  

下記のように表示されれば書き込み完了。
![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png)  


### 3. Connect your phone to the device 
1. Open serial monitor and check the IP address  
(If there is no IP address shown on the serial monitor, you should press the reset button on the device)
下記のコンセントボタン（※８）からシリアルモニターを開き、IPアドレスを確認する。IPアドレスが表示されない場合は、デバイスの表面にある黒いリセットボタンを押してから再度確認する。
![upload](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image18.png)  

2. Connect your phone to the wifi

先ほど設定したWifiが飛んでいることを確認し、そこへスマホを接続する。
（Celler通信をOFFにしておくと、通信が勝手に切り替わらないのでおすすめ）

3. Access the URL shown on the terminal by your phone.  
Make sure that you are on the same network with the one in this script

リンク先に私用のスマホからアクセスする。接続に関する警告が出るが無視して繋げる
※プリズマなど、VPNに接続しているとアクセスできないので切断してからアクセスすること。

 
4. After connect the page, press activate toggle and play with your robot.  
スマホでリンク先に接続した後、画面のアクティブに☑をいれ、中心の円を左右上下に移動させてモーターを操作する. 
 
![drove mode video](https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive_mode2.gif)  

## Pan-Tilt mode:
### 1. Change modes
Edit `platformio.ini` as the following pictures (you can comment out script by putting ";" to top of the sentence)
；を文頭につけるとでコメントアウトができる（緑で書かれているのがコメントアウトされた部分）
白地の部分が有効なので、Driveモードにをアンコメントアウト（有効）する。  

![pantilt mode](https://github.com/rye-m/tiltybot_workshop/blob/main/img/PanTilt_1.gif)
