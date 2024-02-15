# Prep（事前準備）：
※どこかのステップができない場合は連絡いただければより詳しく説明させていただきますが、当日に対面でこちらで代わりに行うこともできるので、できなくても心配せず参加いただければと思います。

### IMPORTANT NORTICE（始める前の確認）:
**- If you use a mac for this workshop, MacOS version needs to be MacOS Sonoma or later.**  
　　　<sub>MacOSを使っている方はOSのバージョンを確認いただき、Sonama以下の場合はSonoma以上に更新をよろしくお願いします。</sub>  　

**- If you are planing to use an iphone for this workshop, iOS version needs to be 17.3.1 or later**  
　　　<sub>また、ワークショップの中でロボットをコントロールする媒体として私物のスマートフォンを使用いただきます。アイフォンのバージョンが17.3.1以下の場合はそれ以上に更新をよろしくお願いします。今回ワークショップのためということで皆様に私物スマートフォンを使用いただく許可は特別にいただいています。</sub>  

**- An iPhone provided by the company doesn't work on this workshop. Please bring your personal phone to the workshop.**     
　　　<sub>会社携帯はセキュリティソフトウェアのためロボットをコントロールするために使えないので、私物のスマートフォンをもってきていただくようによろしくお願いします。インターネットを経由せずロボットとスマホがコミュニケーションできるように繋げるため、外部への情報の漏洩はありません。　　</sub>  


### 1. Install Visual Studio Code and Git.  
 下記のリンクからVisual Studio Code, Git をPCにインストールする。リンク先のマニュアルに沿って行う。インストールの際に設定条件が選べるが全てデフォルトのままで行う。　　
> - [Visual Studio Code](https://code.visualstudio.com/)
> - [Git](https://git-scm.com/download/win)   


### 2. Clone the tilty-bot GitHub repository
 Clone the tilty-bot repo: [Tilty-bot repo](https://github.com/imandel/tiltybot).  
 下記の手順で、[Tiltybotのリポジトリ](https://github.com/imandel/tiltybot)をクローンする。
> 2-1. 今回ワークショップで使用するリポジトリ（使用するソースコードやファイルなどが入ったファイル）をパソコンのローカルにクローンする。任意で保存したい場所（デスクトップなど）を選び、クローン先の場所で右クリックからGit Bashを立ち上げる。

> <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/GitBashHere.png" width="600">

> 2-2. 下記コマンドを入力しクローンを実行する（ctrl+Cが効かない場合は右クリックからメニューを表示して貼り付けを選択） 
>  
>  コマンド　：　`git clone https://github.com/imandel/tiltybot.git`
>  <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/GitClone.png" width="600">


### 3. Install PlatformIO on Visual Studio Code
> 3-1. Search PlatformIO on VSCode and then install it. `View -> Extension -> PlatformIO`  
 PlatformIOをVisual Studio Code 上でインストールする。
 「View（※1）」→「Extension」→　PlatformIO　で検索し、インストールする。  
  <img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image11.png" width="500">

> 3-2. Hit the ant icon![The ant icon](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image5.png) on the left middle for initializing the platform
It might take a while. Need to wait until it finishes on the right bottom.  
インストール後、蟻マーク![The ant icon](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image5.png) （※2）を押してPlatformIOの初期設定を行う。蟻マークを押しただけで勝手に初期設定が始まるので、少し時間がかかるが、右下にFinishと表示されるまで待つ。  
※3の状態は初期設定中  
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image14.png" width="500">  

3. Hit the “Reload now” from right bottom
”Reload now”　と書かれているボタンを押してリロードする。

### 4. Build the project
1. Open tilty-bot repo.   
The ant icon -> Quick access -> Open -> Select the tilty-bot Repo. 
蟻マークを押してPlatformIO を開き、Quick accessから「Open」を押して手順２でパソコンのローカル（デスクトップなど）にクローンしたTiltybotのレポジトリを取り込む。
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image12.png" width="600">　　

2. Hit the First icon (Files) and then select Platformio.ini file. 
左端タブの1番上のファイルアイコン（※３）をから、tiltybot-mainの中にあるplatformio.iniを選択する。（※４）
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image10.png" width="600">   

3. Build the project
Hit the build button and build it.
ビルドボタン(一番下の✓マーク)を押し、ビルドを開始する（※５）
<img src="https://github.com/rye-m/tiltybot_workshop/blob/main/img/image15.png" width="900">




----
Done prep.  
以上で事前準備は完了です。下記リンクの内容は当日、説明を交えながら説明する予定ですので、事前に進める必要はありません。

This is the next step -> [Instruction](https://github.com/rye-m/tiltybot_workshop/wiki/02_Instruction_%E3%83%99%E3%83%BC%E3%82%B9%E3%83%AD%E3%83%9C%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9). 
We are going to do this on 2/23.
