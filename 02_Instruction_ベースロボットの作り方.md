# Instruction/ベースロボットの作り方

This base-robot has 3 different control modes(ロボットの基本的な動き):   
- drive mode: This lets you build a small driving mobile robot  
>　<sub>ドライブモード：このモードでは、車輪を使って動き回るロボットを作れます</sub>  
- tilty mode: This lets you build a simple dashboard robot we designed that can turn and look around  
>　<sub>傾きモード：このモードでは、顔を傾けられるロボットを作れます（傾く機能を必ずしも顔の動きとして使う必要はないです）</sub>  
- 2motor mode: This lets you control each motor's position from 0-360°. It can be helpful for designing your own robot.  
>　<sub>２モーターモード：このモードでは、２つのモーターが０－３６０°動かせます。  </sub>

In this instruction, you need to upload the app you build beforehand to TinyPICO.    
After that, you can build a base-robot using the kits.  
> <sub> 本インストラクションでは、先にソフトウェアの設定を行いその後ハードウェアの組み立てを行います。</sub>

## Before you start（始める前に）...    
- Make sure you are using iOS 17.3 or later (iPhone users)  
> <sub> iPhoneの方はiOSが１７．３以上にする    </sub>
- Make sure you are using MacOS Sonoma or later (Mac users)  
> <sub> Macの方はOSがSonoma以上にバージョンアップを行っておく  </sub>    
- Be aware you can't use "company-phone" for this workshop  
> <sub> 会社携帯は使えません    </sub>
- Attach TinyPICO and Dynamixels to your laptop    
> <sub> 下記の通り、ロボットのコア部分とPCをUSBケーブルで接続する。  </sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7822.jpg" width="500">

## Software Instructions
### 1. Change settings

`platformio.ini` is a configuration file for microcontroller projects. You can use it to select what code is uploaded to the TinyPico. You can select which mode by editing this file.
Edit `platformio.ini` as the following pictures (you can comment out script by putting ";" to top of the line). 
[comment out](https://www.w3schools.io/file/ini-comments-syntax/)   
> <sub> ベースロボットの動きが３種類あるので任意の動きを試してみる。左タブの一番上「Explore」をクリックし、最下にある「platformio.ini」というファイルを開く。２８行目あたりの下記の３つの中から試したいモードの行を有効にし、残り２つをコメントアウトする。

+<2motor.cpp>　、　+<tilty.cpp>　、　+<drive.cpp>

「；」を文頭につけるとでコメントアウトができる（緑で書かれているのがコメントアウトされた部分）
白地の部分が有効なので、任意のモードをアンコメントアウト（有効）する。  

For example, the following images show it's 2motor mode.
（下記画像は2motorモードが有効化されていることを示している）　　　　 </sub> 

<!--<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive.png" width="300">-->
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SelectingMode.png" width="400">

For the rest of this section we will keep the robot in 2motor mode. When you decide which kind of robot to build you can change the mode in this step.  
> <sub> 以降の手順では、2motorモードを使用します。他のモードを使用したいときは、上記手順でモードの変更を行ってください</sub> 

### 2: Set Wifi info

Your robot will host a local web server and a wifi network (*without internet*). You can then join this network on your phone and go to a web page to control the robot. There are many groups and we want to make sure each robot has its own network.
 Edit `network.h` and set up wifi ssid (ssid need to be unique, so we recommend you use your name).  
> <sub> このデバイスはローカルネットワークのホストとなることができます（インターネットには接続できない）。このローカルネットワークにスマホ経由で参加することで、Webブラウザからロボットを操作することができます。`network.h`を編集して、WifiのSSIDとパスワードを設定してください。ネットワーク名は各自異なる名前を設定してください（分かりやすいようグループ名での命名を推奨します）。</sub> 
 <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/networkh.png" width="600"> 

### 3. Upload the microcontroller code to TinyPICO
 We need to upload two kinds of code to the microcontroller. First we will upload the firmware which is written in C++. This is what tells the controller to host a wifi network, start a web server, and communicate with the robot and the browser. All of these functions are specified in the `src` directory. Upload firmware data to the device by hitting the upload button (also at the bottom "->")  　
> <sub> マイクロコントローラー（TinyPICO）に、2種類のコードをアップロードします。一つ目はC++で書かれたファームウェアで、このコードはWiFiネットワークをホストしたり、Webサーバを立ち上げたり、ロボットやWebブラウザと通信するような機能を担当しています。下記の右矢印のボタン（※６）を押し、編集したファイルをデバイスに書き込んでください（アップロード)</sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/Upload.png" width="700">  

> <sub> 下記のように表示されれば書き込み完了  </sub> 

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="500">  

### 4. Build Filesystem image
The second kind of code is the browser client code. This is the HTML, JavaScript, and CSS that runs on the browser on your phone. It is stored in the `data` folder. We need to upload it to the TinyPico in flash memory that is separate from the rest of the firmware. First we need to build it:  
Ant icon -> Platform -> Build Filesystem Image  

![](https://github.com/rye-m/tiltybot_workshop/blob/main/img/BuidFilesystemImage.png)

![image](https://github.com/rye-m/tiltybot_workshop/assets/112519146/2159777f-b5fb-4be2-8d79-6e6c307fda3d)
![image](https://github.com/rye-m/tiltybot_workshop/assets/112519146/cc31db73-ecd5-4de3-bfa7-aa9b636d6588)
> <sub>2つ目のコードは、ブラウザ用のコードです。HTMLやJavaScript、CSSを使ったブラウザ上で動くツールを構築しています。このファイルは、一度アップロードすれば、コードを修正しない限り再アップロードする必要なありません。「蟻アイコン（※２大きいほう）」→　「Platform」→「Build Filesystem Image」でFilesystem imageをビルドしてください。</sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SerialMonitor.png" width="200">

> <sub>下記のように表示されれば書き込み完了。 <br>
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="300">

### 5. Upload Filesystem image

Then we upload it to flash memory:  
Ant icon -> Platform -> Upload Filesystem Image. (NOT OTA!!)  
> <sub> Filesystem imageをアップロードする。  
「蟻アイコン（※２大きいほう）」→　「Platform」→「Upload Filesystem Image」  </sub>

![](https://github.com/rye-m/tiltybot_workshop/blob/main/img/UploadfilesystemImage.png)

> <sub>※必ずVisual Studio Code の右下に下記のMonitor（※７）が開いていないことを確認する。開いていた場合はカーソルをMonitorの文字の上にもっていって、ゴミ箱マークを押して消してからアップロードを行う。</sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image9.png" width="300">

下記のように表示されれば書き込み完了。 <br>
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="300">


### 6. Connect your phone to the device 
6-1. Open serial monitor and check the IP address  
(If there is no IP address shown on the serial monitor, you should press the reset button on the device)  
![image](https://github.com/rye-m/tiltybot_workshop/assets/112519146/2899a6cf-d407-4d7a-9d74-4ada18d4a6d3)
> <sub>下記のコンセントボタン（※８）からシリアルモニターを開き、IPアドレスを確認する。IPアドレスが表示されない場合は、デバイス（ロボット）の表面にある黒いリセットボタンを押してから再度確認する。</sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image18.png" width="700">

↓Reset Butten  （リセットボタン）

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7790.jpg" width="300">  



　　
6-2. Connect your phone to the wifi  

> <sub>スマホの設定画面で先ほど自分で設定したWifiが飛んでいることを確認し、そのWifiに自分で設定したパスワードを入力してスマホを接続する。
（Celler通信をOFFにしておくと、通信が勝手に切り替わらないのでおすすめ） </sub>

6-3. Access the URL shown on the terminal from your phone.  
Make sure that you are on the same network with the one in this script  

Visual Studio Code のTerminalに表示されているリンク先に私用のスマホからアクセスする。接続する際に下記のような警告が出るが無視して繋げる。  
> <sub>※プリズマなど、VPNに接続しているとアクセスできないので切断してからアクセスすること。 </sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SettingForPhone.png" width="400">
 
6-4. Check if there is the connection between your phone and the TinyPICO.(コネクションの確認)
If you successfully to connect your phone to Tiny PICO, you will see the control panel shown below. Hit the "Activate" button, and move the circle on the slide bar. If there are numbers shown in the serial monitor, you are connected.
> <sub>もしスマートフォンとロボットの接続がうまくいっていた場合は、スマートフォン上の円を触るとVisual Studio CodeのTerminal画面に数値が表示される。スマートフォンをコントロールして、その数値が変わることが確認できれば接続が成功している。 </sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7806.PNG" width="300"> 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/2motermodeZero.png" width="500"> 

Enjoy messing around with the motors.  
PLEASE MAKE SURE THAT BOTH MOTORS' POSITION SHOULD BE 0 BEFORE YOU UNPLUG THEM!! You don't have to do this every time, but it will be helpful for later.　　
> <sub>他のモードに切り替えるためにモーターを外す際は、両方のモーターのポジションが０であることを確認する。一度モーターのポジションを設定したら、そのあと手でモーターの位置を無理に変えないようにしてください。ティルティーモードを組み立てるときに、モーターのポジションは０である必要があります </sub>
<br>
<br>

### 7. Audio
In addition to movement, we would like our robot to make sounds. In this section, you will learn how to use Audio feature of this app. 

**1. Connect to a bluetooth speaker**
1-1. Turn on a bluetooth speaker by pressing the power button.
> <sub>Bluetoothスピーカーの電源を入れる。  </sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7758.png" width="300">   

1-2. Have another member of your group connect their phone to the same wifi network. connect their phone to the bluetooth speaker. 
> <sub>Bluetoothスピーカにスマホを接続する. (TODO: add a link for the instruction of the speaker).  </sub> 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8803.PNG" width="300"> 


**2. How to use Audio function for Tiny PICO**. 
2-1. Connect your phone to the router with your wifi network.
In the browser, connect to `https://{IP address}/sounds.html`. If requested, allow the website access to the microphone.  
> <sub>スマホのブラウザで`https://{IP address}/sounds.html`に接続を行う。もし、マイクへのアクセス許可を求められた場合は、アクセスを許可する.   </sub> 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8798.PNG" width="300">
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8797.PNG" width="300">  

2-2. Start and stop recording  
Hit the "record" button and start recording. when it's recording, the number on the screen counts up. In order to finish recording, hit the > "Stop" button.  
> <sub>"record"ボタンを押し録音を開始する。録音中は画面に表示されるタイマーで、録音時間を確認することができる。録音を終了するには、"Stop"ボタンを押す。   </sub>
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8799.PNG" width="300">   

2-3. Save recording  録音した音を保存する
After you hit the "Stop" button, the pop-up will appears. You need to name the recording, and hit the "OK" button to save the data.  
> <sub>"Stop"ボタンを押した後"\'名前をつけて保存'のポップアップが出るので、任意の名前を入力した後に"OK"ボタンを押す.   </sub>
img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8801.PNG" width="300">  

2-4. Play recording　再生
In order to play sound, hit the play button.  
> <sub>再生ボタンを押すことで、音の再生ができます.  
※コントロール画面を更新してしまうと録音した音が消えてしまうので注意してください。</sub>

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_8800.PNG" width="300">  


<br>


### Continue with [Hardware](https://github.com/rye-m/tiltybot_workshop/wiki/03_Hardware)
