# チケット駆動開発について

# Issue-driven development

## Overview

　Issueドリブン開発(課題駆動開発、チケット駆動開発とも)は、*issue*つまり実装における課題をタスクとして管理・運用する開発手法です。  
　新規機能の追加やバグ修正などをissueとして立て、それを解決するためのブランチを切り、コミットやPRで適宜issueを参照しながら開発を進めるというフローを取ります。

## Workflow

　ここでは、~~かろうじて~~Issueドリブンと呼べるリポジトリとして [Enchan1207/YoutubeKit](https://github.com/Enchan1207/YoutubeKit) を例に話を進めていきます。

### 1. create new issue

　まずは開発作業の起点となるissueを立てます。`bug`や`enhancement`など、適宜ラベルをふっておくと後々の管理がラクです。

<img width="800" alt="スクリーンショット 2021-05-02 16 41 22" src="https://user-images.githubusercontent.com/51850597/116806010-4a358480-ab65-11eb-87df-e50b1ba33878.png">

### 2. create and switch new branch

　立てたissueには自動で番号が振られます。(ここでは`#11`)

<img width="800" alt="スクリーンショット 2021-05-02 16 45 18" src="https://user-images.githubusercontent.com/51850597/116806108-d647ac00-ab65-11eb-9fae-dbaa5fa11ad6.png">

　この番号を参照する形で新規ブランチを立てます。

```
git switch -c issue/11-APIResponseCache
```

　このように「一つのissueに一つのブランチが対応する」状態を作り、以降の作業は基本的にこのブランチ以下で行うようにします。

### 3. refer issue in commit message

　コミットメッセージ内に`#{issue番号}`を含めることで、issueとの相互参照が可能になります。  
　どこまで実装したか、またそれに伴い発生した課題などをissue内で整理できるため、非常に便利です。

<img width="800" alt="スクリーンショット 2021-05-02 17 07 13" src="https://user-images.githubusercontent.com/51850597/116806557-d9906700-ab68-11eb-8b96-555fc2f07558.png">  

コミットログには以下のように表示されます。`#{issue番号}`をクリックすると該当するissueに飛びます。

<img width="800" alt="スクリーンショット 2021-05-02 17 08 09" src="https://user-images.githubusercontent.com/51850597/116806571-f9c02600-ab68-11eb-8639-687a2f477768.png">

### 4. PR & merge

　issueが一通り片付いたら、本流のブランチ(`master`, `develop`等)にPRを立てます。個人開発であればそのままmergeしてしまっても構わないでしょう。

<img width="800" alt="スクリーンショット 2021-05-02 17 10 58" src="https://user-images.githubusercontent.com/51850597/116806634-6509f800-ab69-11eb-903f-ea9408514d11.png">

### 5. publish release

　溜まったissueを消化したら、新しいreleaseを立てます。**releaseは必ず本流のブランチで立てるよう注意してください。**  
　この時、バージョンナンバーは[Semantic versioning](https://semver.org/lang/ja/)を参考にすると管理が容易になります(過去のバージョンのバグ修正もissueとして扱うことができるようになるため)。  

<img width="800" alt="スクリーンショット 2021-05-02 17 13 42" src="https://user-images.githubusercontent.com/51850597/116806698-c16d1780-ab69-11eb-80b7-fb36ec0960cc.png">

### 6. organize

　issueをクローズし、対応するリモートブランチを削除したらタスク終了です。[insights/network](https://github.com/Enchan1207/YoutubeKit/network)を確認すると、本流ブランチを中心にいくつものブランチが切られてはmergeされを繰り返すエロ画像を拝むことができます。

<img width="800" alt="スクリーンショット 2021-05-02 17 18 30" src="https://user-images.githubusercontent.com/51850597/116806913-08a7d800-ab6b-11eb-9d6c-1f1f95d61d85.png">

ありがとうございました。