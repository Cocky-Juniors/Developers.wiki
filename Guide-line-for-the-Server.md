# サーバーサイド命名規則

# データベース設計

## テーブル
* ユーザーの情報を管理するテーブル(users_data)
* タスクの情報を管理するテーブル(tasks_data)

## カラム
* id
そのユーザー，そのタスクに対して1つ割り当てられる
* datatype
そのユーザーの何の情報なのかが入る
* datavalue
実際のデータが入る

## datatype
### users_data
* mailAddress
* password
* userName
* hostflag
* communityId
* communityName

### tasks_data
