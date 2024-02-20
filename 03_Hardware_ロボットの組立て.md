## Hardware Instructions
In the afternoon session we will encourage you to try building your own robot. For now, we have provided instructions for two example robots, a driving robot and a dashboard robot. As a team pick which robot you want to build.
午後のセッションでは自由にロボットを作っていただきますが、本セッションでは下記2つの中からどちらかを選んでいただき、試しに一度作っていただきロボットの構造について理解を深めていただくということを行います。


| Driving Robot | Dashboard Robot |
|---------------|----------------|
| <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive_mode2.gif" width="300"> |  <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/PanTilt_1.gif" width="300"> |




### 1. Build the base robot
Build the robot like the picture below. Connect the board to your laptop for the next step.  
写真のようにロボットのコア部分を組み立て、USB　A－Cケーブルを使ってPCと接続する。  
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7787.JPG" width="500"> 



#### Drive mode:
> 1. Screw the axle piece show below to a motor.  
>    ネジを用いて、白い軸パーツをタイヤに取り付ける.  
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7785.jpg" width="200">
>
> 2. Insert the axle into the wheel  
>    白いパーツをタイヤに差し込む.      
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7817.jpg" width="200">
>
> 3. Build a base with cardboard   
>    ダンボールを使ってモータを取り付ける台をつける.  
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7818.jpg" width="200">
>
> 4. Attach 2 Dynamixels and a roller ball to the base in the middle. The wheels should form a triangle.  
     2つのモータと、360度タイヤをダンボールで作った台に貼り付ける。この際、モータ2つとタイヤの位置が三角形になりきちんとバランスを取れるよう配置する。  
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7819.jpg" width="200">. 
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7844.jpg" width="200">
>
> 5. Make sure you upload the Drive mode code to the robot by editing `platformio.ini`. Add a comment (;) in front of `;+<2motor.cpp>` and uncommenting `+<drive.cpp>`. Upload the new firmware by pressing the small arrow button on the bottom of the screen.  
>    `platformio.ini`を編集し、Driveモードを選択する。その後コードをアップロードする。  
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/drivemode_upload.png" width="200">
>
> 6. Connect your phone to the wifi network with your name. Ignore any notifications that say you don't have internet. Go to the website that is printed in the serial monitor, if you don't see it, try pressing the reset button. The URL will look like `HTTPS://192.168.XX.YY/drive.html` where `XX` and `YY` are numbers.  
    先ほど任意に設定したWifiに、スマホを接続する。「インターネット無し」や「接続がプライベートではありません」等のエラーは全部無視してよい。シリアルモニタにURLが表示されるので、そのアドレスにスマホのブラウザ経由でアクセスを行う。URLが表示されない場合は、デバイスのリセットボタンを押して、URLを表示させる。URL は`HTTPS://192.168.XX.YY/drive.html` のように表示される（ `XX` と `YY` は数字）。     <br>
> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/Drivemode_IPaddress.png" width="200">
>
> 7. After you connect to the page, press activate toggle and play with your robot.    
>  スマホでリンク先に接続した後、画面のアクティブに☑をいれ、中心の円を左右上下に移動させてモーターを操作する.  
> ![drive mode video](https://github.com/rye-m/tiltybot_workshop/blob/main/img/drive_mode2.gif)  
 
<!-- 
##### 2motors mode:
 2motors mode: After connect the page, press activate toggle and play with your robot.    
 スマホでリンク先に接続した後、画面のアクティブに☑をいれ、2つのバーを左右にスライドさせることでモーターを操作する.
 
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/2motor.png" width="400">   -->


#### Pan-Tilt mode:
> 1.  By the end of [02_Instruction](./02_Instruction_ベースロボットの作り方.md) your robot should be in 2motor mode. Connect your phone to the wifi network with your name. Ignore any notifications that say you don't have internet. Go to the website that is printed in the serial monitor, if you don't see it, try pressing the reset button. The URL will look like `HTTPS://192.168.XX.YY/2motor.html` where `XX` and `YY` are numbers.  
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/2motormode_ip.png" width="400"> 
>
> 2. After you connect to the page, set both motor positions to 0. The motors need to be in this position to correctly assemble the robot.  
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7806.PNG" width="150"> 
>
> 3. Attach the robot "head" as depicted in the image below. It should be "looking" forward while still in the 0 position. You screw up through the hinge bracket into the small holes on the motor front. 
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7811.JPG" width="400">    
>
> 4. Take motor 2 and attach *just* the idler and idler cap as seen in the diagram below.  
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/3D.webp" width="400">    
>
> 5. Take the "head" and hinge assembly and attach it in the orientation seen below. > Note the LED at the top of motor 2 should be facing you. **Make sure the wheel is in the same position!! Please don't rotate them!!**.   
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7789.jpg" width="400">   
>
> 6. Make sure you upload the tilty mode code to the robot by editing `platformio.ini`. Add a comment (;) in front of `;+<2motor.cpp>` and uncommenting `+<tilty.cpp>`. Upload the new firmware by pressing the small arrow button on the bottom of the screen.  
>
> 7. Connect your phone to the wifi network with your name. Ignore any notifications that say you don't have internet. Go to the website that is printed in the serial monitor, if you don't see it, try pressing the reset button. The URL will look like `HTTPS://192.168.XX.YY/drive.html` where `XX` and `YY` are numbers.  
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/Tilty_upload.png" width="400">  
>
> 8. After you connect to the page, press activate toggle and play with your robot.  
>     <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/PanTilt_1.gif" width="300">   

<!-- >> 3-1. Attach the 3D bracket to a motor whose ID is 1. **Make sure the wheel is in the same position!! Please don't rotate them!!**. 
>> 
>> 3-2. Attach the circle part to a motor whose ID is 2.  
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7774.JPG" width="300"> 
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/IMG_7775.JPG" width="150"> 
 
>> 3-3. Attach the 3D bracket to a 2nd motor.  
>> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/SmallB.webp" width="400">   -->
<!-- > 4. Make sure the position is same as before. Connect to the wifi and see if their wheels' position is 0. -->

<!-- <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/PanTilt_1.gif" width="500">  -->