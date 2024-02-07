# Prep（事前準備）：

### 1. Install Visual Studio Code and Git.  
- [Visual Studio Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/download/win)  

Follow quick setting up from the website.  

Visual Studio Code, Git をPCにインストールする。公式ウェブサイトに載っているマニュアルに沿って行う。インストールの際に設定条件が選べるが全てデフォルトのままで行う。

### 2. Clone the tilty-bot GitHub repository
Clone the tilty-bot repo: [Tilty-bot repo](https://github.com/imandel/tiltybot)   
`[Code] -> Download ZIP`  
[GitHubレポジトリ](https://github.com/imandel/tiltybot)から、下記の手順で、Tiltybotのリポジトリをクローンする。
1. クローン先(任意)の場所で右クリックからGit Bashを立ち上げる. 
![Git Bash Here](https://www.google.com/url?sa=i&url=https%3A%2F%2Fblog.charonworks.com%2F2019%2F10%2Fgit-bash-git-bash-here.html&psig=AOvVaw2gXNnYKJ5CYVXFxwe16xgS&ust=1707409056083000&source=images&cd=vfe&opi=89978449&ved=0CBMQjRxqFwoTCNDi28vQmYQDFQAAAAAdAAAAABAI)
3. 下記コマンドを入力. 
`Git Clone https://github.com/imandel/tiltybot.git`
4. 下記表示が出たら成功


### 3. Install PlatformIO on Visual Studio Code
1. Search PlatformIO on VSCode and then install it.    
`View -> Extension -> PlatformIO`  
PlatformIOをVisual Studio Code 上でインストールする。
「View（※1）」→「Extension」→　PlatformIO　で検索し、インストールする。
![Installing PlatformIO](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image11.png)
2. Hit the ant icon![The ant icon](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image5.png) on the left middle for initializing the platform
It might take a while. Need to wait until it finishes on the right bottom. 
インストール後、蟻マーク![The ant icon](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image5.png) （※2）を押してPlatformIOの初期設定を行う。少し時間がかかるが、右下にFinishと表示されるまで待つ。
※3の状態は初期設定中
![Initializing Platform IO](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image14.png) 
3. Hit the “Reload now” from right bottom
”Reload now”　と書かれているボタンを押してリロードする。

### 4. Build the project

1. Open tilty-bot repo.   
The ant icon -> Quick access -> Open -> Select the tilty-bot Repo. 
蟻マークを押してPlatformIO を開き、Quick accessから「Open」を押してローカルにクローンしたTiltybotのレポジトリを取り込む。
![Open the repo](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image12.png) 　　

2. Hit the First icon (Files) and then select Platformio.ini file. 
左端タブの1番上のファイルアイコン（※３）をから、tiltybot-mainの中にあるplatformio.iniを選択する。（※４）
![Open the ini file](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image10.png)   

3. Build the project
Hit the build button and build it.
ビルドボタン(一番下の✓マーク)を押し、ビルドを開始する（※５）
![Open the ini file](https://github.com/rye-m/tiltybot_workshop/blob/main/img/image18.png)   

