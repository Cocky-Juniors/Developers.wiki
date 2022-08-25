# API
## checkaccount
### about
ユーザーのメールアドレスが登録されているか確認する
### input
- mailAddress
### output
- True: メールアドレスが存在する場合
- False: メールアドレスが存在しない場合
### exception
~~メールアドレスを存在しない場合を例外にしても良い？~~

## createcommunity
### about
コミュニティ，ユーザーアカウントを作成する
### input
- communityName
- userName
- mailAddress
- password
### output
- userId
- userName
- password
- mailAddress
- hostFlag: bool(True)
- communityId
- communityName
- point: int(50000)
- applicationTask
- progressionTask
- completionTask
### exception
ユーザーのメールアドレスがすでに登録されている場合
code: 251
body: {"userId": "","userName": "","password": "","mailAddress": "","userImage": "","hostFlag": False,"point": 0,"communityId": [""],"communityName": [""],"applicationTask": [""],"progressionTask": [""],"completionTask": [""],}

## createlabel
### about
ラベルを作成する
### input
- taskLabel={"labelName":, "", "labelColor": ""}
- communityId
### output
- labelName
- labelColor
### exception
既に存在するラベルを作成した場合
code: 461
body: message: 既に存在するラベル名です

## createtask
### about
新しいタスクを登録する
### input
- taskName
- taskDetail
- taskPoint
- taskLimit
- taskState
- specifyUserId
- issueUserId
- accceptUserId
- communityId
- parentTaskId
- labelNames
### output
- bool(True)
### exception


## getalllabels
### about
指定したコミュニティのラベルを返す
### input
- communityId
### output
- labelName
- labelColor
### exception
ラベルが存在しない場合
code: 251
body: message: ラベルが存在しません

## getalltasks
### about
指定したコミュニティのタスクを返す
### input
- communityId
### output
- taskId
- taskName
- taskDetail
- taskLimit
- taskPoint
- taskState
- specifyUserId
- specifyUserImage
- specifyUserName
- issueUserId
- issueUserImage
- issueUserName
- acceptUserId
- acceptUserImage
- acceptUserName
- parentTaskId
- labelName
### exception
タスクが存在しない場合
code: 251
body: message: Taskが存在しません

## getalltaskslabels
### about
指定したコミュニティのタスクとラベルを返す
### input
- communityId
### output
- Task:
  - taskId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
- TaskLabel:
  - labelName
  - labelColor
### exception
タスクが存在しない場合
code: 253

ラベルが存在しない場合
code: 252

タスクもラベルも存在しない場合
code: 251

## joincommunity
### about
既に存在するコミュニティを指定してユーザを登録する
### input
- communityId
- userName
- mailAddress
- password
### output
- Task:
  - taskId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
- TaskLabel:
  - labelName
  - labelColor
- User:
  - userId
  - userName# API
## checkaccount
### about
ユーザーのメールアドレスが登録されているか確認する
### input
- mailAddress
### output
- True: メールアドレスが存在する場合
- False: メールアドレスが存在しない場合
### exception
~~メールアドレスを存在しない場合を例外にしても良い？~~

## createcommunity
### about
コミュニティ，ユーザーアカウントを作成する
### input
- communityName
- userName
- mailAddress
- password
### output
- userId
- userName
- password
- mailAddress
- hostFlag: bool(True)
- communityId
- communityName
- point: int(50000)
- applicationTask
- progressionTask
- completionTask
### exception
ユーザーのメールアドレスがすでに登録されている場合
code: 251
body: {"userId": "","userName": "","password": "","mailAddress": "","userImage": "","hostFlag": False,"point": 0,"communityId": [""],"communityName": [""],"applicationTask": [""],"progressionTask": [""],"completionTask": [""],}

## createlabel
### about
ラベルを作成する
### input
- taskLabel={"labelName":, "", "labelColor": ""}
- communityId
### output
- labelName
- labelColor
### exception
既に存在するラベルを作成した場合
code: 461
body: message: 既に存在するラベル名です

## createtask
### about
新しいタスクを登録する
### input
- taskName
- taskDetail
- taskPoint
- taskLimit
- taskState
- specifyUserId
- specifyUserImage
- specifyUserName
- issueUserId
- issueUserImage
- issueUserName
- accceptUserId
- accceptUserImage
- accceptUserName
- communityId
- parentTaskId
- labelName
### output
- Task:
  - taskId
  - communityId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
- TaskLabel:
  - labelName
  - labelColor

### exception


## getalllabels
### about
指定したコミュニティのラベルを返す
### input
- communityId
### output
- labelName
- labelColor
### exception
ラベルが存在しない場合
code: 251
body: message: ラベルが存在しません

## getalltasks
### about
指定したコミュニティのタスクを返す
### input
- communityId
### output
- Task
  - taskId
  - communityId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
### exception
タスクが存在しない場合
code: 251
body: message: Taskが存在しません

## getalltaskslabels
### about
指定したコミュニティのタスクとラベルを返す
### input
- communityId
### output
- Task:
  - taskId
  - communityId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
- TaskLabel:
  - labelName
  - labelColor
### exception
タスクが存在しない場合
code: 253

ラベルが存在しない場合
code: 252

タスクもラベルも存在しない場合
code: 251

## joincommunity
### about
既に存在するコミュニティを指定してユーザを登録する
### input
- communityId
- userName
- mailAddress
- password
### output
- Task:
  - taskId
  - taskName
  - taskDetail
  - taskLimit
  - taskPoint
  - taskState
  - specifyUserId
  - specifyUserImage
  - specifyUserName
  - issueUserId
  - issueUserImage
  - issueUserName
  - acceptUserId
  - acceptUserImage
  - acceptUserName
  - parentTaskId
  - labelName
- TaskLabel:
  - labelName
  - labelColor
- User:
  - userId
  - userName
  - password
  - mailAddress
  - hostFlag
  - communityId
  - communityName
  - userImage
  - point
  - applicationTask
  - progressionTask
  - completionTask
### exception
コミュニティIDが存在しない場合
code: 461
body: error: communityIdが存在しません

## resettable
### about
ユーザーテーブルのデータを削除する
### input
- 
### output
- 
### exception


## signin
### about
ユーザーのメールアドレスとパスワードでユーザ認証する
### input
- mailAddress
- password
### output
- True
- False
### exception
データベースにメールアドレスが登録されていない場合
code: 461
body: False

## getallusers
### about
コミュニティのメンバーを返すAPI
### input
- communityID
### output
- UserData
  - userId
  - userName
- communityId
### exception
  - password
  - mailAddress
  - hostFlag
  - communityId
  - communityName
  - userImage
  - point
  - applicationTask
  - progressionTask
  - completionTask
### exception
コミュニティIDが存在しない場合
code: 461
body: error: communityIdが存在しません

## resettable
### about
ユーザーテーブルのデータを削除する
### input
- 
### output
- 
### exception


## signin
### about
ユーザーのメールアドレスとパスワードでユーザ認証する
### input
- mailAddress
- password
### output
- True
- False
### exception
データベースにメールアドレスが登録されていない場合
code: 461
body: False