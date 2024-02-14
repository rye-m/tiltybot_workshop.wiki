# Instruction/ベースロボットの作り方

This base-robot has 3 different control modes: 
- drive mode: This lets you build a small driving mobile robot
- tilty mode: This lets you build a simple dashboard robot we designed that can turn and look around
- 2motor mode: This lets you control each motor's position from 0-360°. It can be helpful for designing your own robot.

In this instruction, you need to upload the app you build beforehand to TinyPICO.  
After that, you can build a base-robot using the kits.

## Before you start...  
- Make sure that you are using iOS 17.3 or later (If you will use iPhone)  
- Make sure that you are using MacOS Sonoma or later (If you will use Mac)  
- Be aware that you can't use "company-phone" for this workshop  


## Software Instructions
### 1. Change settings
1-1. Change modes  
`platformio.ini` is a configuration file for microcontroller projects. You can use it to select what code is uploaded to the TinyPico. You can select which mode by editing this file.
Edit `platformio.ini` as the following pictures (you can comment out script by putting ";" to top of the line). 
[comment out](https://www.w3schools.io/file/ini-comments-syntax/)   
ベースロボットの動きが３種類あるので任意の動きを試してみる。左タブの一番上「Explore」をクリックし、最下にある「platformio.ini」というファイルを開く。２８行目あたりの下記の３つの中から試したいモードの行を有効にし、残り２つをコメントアウトする。

+<2motor.cpp>　、　+<tilty.cpp>　、　+<drive.cpp>

「；」を文頭につけるとでコメントアウトができる（緑で書かれているのがコメントアウトされた部分）
白地の部分が有効なので、任意のモードをアンコメントアウト（有効）する。  

For example, the following images shows it's 2motor mode.
（下記画像は2motorモードが有効化されていることを示している）　　　　

<!--<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive.png" width="300">-->
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SelectingMode.png" width="300">

1-2: Set Wifi info

Your robot will host a local web server and a wifi network (*without internet*). You can then join this network on your phone and go to a web page to control the robot. There are many groups and we want to make sure each robot has its own network.
 Edit `network.h` and set up wifi ssid (ssid need to be unique, so we recommend you use your name).  
 <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/networkh.png" width="500"> 

### 3. Upload the microcontroller code to TinyPICO
 We need to upload two kinds of code to the microcontroller. First we will upload the firmware which is written in C++. This is what tells the controller to host a wifi network, start a web server, and communicate with the robot and the browser. All of these functions are specified in the `src` directory.
 Upload firmware data to the device by hitting the upload button (also at the bottom "->")  
下記の右矢印のボタン（※６）を押し、編集したファイルをデバイスに書き込む（アップロードする)
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/Upload.png" width="300">

下記のように表示されれば書き込み完了
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="300">

### 4. Build Filesystem image
The second kind of code is the browser client code. This is the HTML, JavaScript, and CSS that runs on the browser on your phone. It is stored in the `data` folder. We need to upload it to the TinyPico in flash memory that is separate from the rest of the firmware. First we need to build it:  
Ant icon -> Platform -> Build Filesystem Image  
Filesystem imageをビルドする。「蟻アイコン（※２大きいほう）」→　「Platform」→「Build Filesystem Image」

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SerialMonitor.png" width="200">

下記のように表示されれば書き込み完了。

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="300">

### 5. Upload Filesystem image

Then we upload it to flash memory:  
Ant icon -> Platform -> Upload Filesystem Image. (NOT OTA!!)  
Filesystem imageをアップロードする。  
「蟻アイコン（※２大きいほう）」→　「Platform」→「Upload Filesystem Image」  
※必ずVisual Studio Code の右下に下記のMonitor（※７）が開いていないことを確認する。開いていた場合はカーソルをMonitorの文字の上にもっていって、ゴミ箱マークを押して消してからアップロードを行う。

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image9.png" width="300">

下記のように表示されれば書き込み完了。

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image7.png" width="300">


### 6. Connect your phone to the device 
4-1. Open serial monitor and check the IP address  
(If there is no IP address shown on the serial monitor, you should press the reset button on the device)  
下記のコンセントボタン（※８）からシリアルモニターを開き、IPアドレスを確認する。IPアドレスが表示されない場合は、デバイス（ロボット）の表面にある黒いリセットボタンを押してから再度確認する。
  
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image18.png" width="300">
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7790.jpg" width="300">  


6-2. Connect your phone to the wifi  

スマホの設定画面で先ほど自分で設定したWifiが飛んでいることを確認し、そのWifiに自分で設定したパスワードを入力してスマホを接続する。
（Celler通信をOFFにしておくと、通信が勝手に切り替わらないのでおすすめ）

6-3. Access the URL shown on the terminal from your phone.  
Make sure that you are on the same network with the one in this script  

Visual Studio Code のTerminalに表示されているリンク先に私用のスマホからアクセスする。接続する際に下記のような警告が出るが無視して繋げる。  
※プリズマなど、VPNに接続しているとアクセスできないので切断してからアクセスすること。

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SettingForPhone.png" width="400">
 
6-4. Check if there is connection between your phone and the TinyPICO.
If you succedd to connect your phone to Tiny PICO, you will see the controll panel shown below. Hit the "Activate" button, and move the circle on the slide bar. If there are numbers shown in the sereal monitor, you can successfly connected.
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7806.PNG" width="150"> 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/connectionestablished.PNG" width="250"> 

Enjoy messing around with the motors.  
PLEASE MAKE SURE THAT BOTH MOTORS' POSITION SHOULD BE 0 BEFORE YOU UNPLUG THEM!! 


## Audio set up Instructions
In this section, you will learn how to use Audio feature of this app.  
Please follow the instruction  in: 
[01_Audio_オーディオ](https://github.com/rye-m/tiltybot_workshop/wiki/Others_01_Audio_%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA)   



## Hardware Instructions
### 1. Build the base robot
Build the robot like the picture below. Connect the board to your laptop for the next step.  
写真のようにロボットのコア部分を組み立て、USB　A－Cケーブルを使ってPCと接続する。  
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7787.JPG" width="500"> 



##### Drive mode:
> 1. Attach the white parts to a wheel
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7785.jpg" width="200">

> 2. Attach the wheel to the Dynamixel
> 3. Build a base with cardboard
> 4. Attach 2 Dynamixels and a balance ball to the base
> 5. Drive mode: After connect the page, press activate toggle and play with your robot.    
>  スマホでリンク先に接続した後、画面のアクティブに☑をいれ、中心の円を左右上下に移動させてモーターを操作する.  

> ![drive mode video](https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive_mode2.gif)  
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive_mode2.gif" width="500">  

##### 2motors mode:
 2motors mode: After connect the page, press activate toggle and play with your robot.    
 スマホでリンク先に接続した後、画面のアクティブに☑をいれ、2つのバーを左右にスライドさせることでモーターを操作する.
 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/2motor.png" width="400">  


##### Pan-Tilt mode:
> 1. Follow the instruction of 2motors mode in order to initialize the position of the motor. 
> 2. After connect to the wifi, make sure that both motors are at the position of 0. The motors should be in this position, in order to move tilty bot correctly.   
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7789.JPG" width="400">   

> 3. Unplug all cable from Dynamixels and start putting together as follows. 
>> 3-1. Attach the 3D bracket to a motor whose ID is 1. **Make sure the wheel is in the same position!! Please don't rotate them!!**. 
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/3D.webp" width="400">   
>> 3-2. Attach the circle part to a motor whose ID is 2.  
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7774.JPG" width="300"> 
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7775.JPG" width="150"> 
 
>> 3-3. Attach the 3D bracket to a 2nd motor.  
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SmallB.webp" width="400">  
> 4. Make sure the position is same as before. Connect to the wifi and see if their wheels' position is 0.

<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/PanTilt_1.gif" width="500"> 