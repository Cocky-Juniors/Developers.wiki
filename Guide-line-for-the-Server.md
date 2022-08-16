# サーバーサイド命名規則

# データベース設計

## テーブル
### users_data
* ユーザーの情報を管理するテーブル
### tasks_data
* タスクの情報を管理するテーブル


## カラム
* id  
そのユーザー，そのタスクに対して1つ割り当てられる．  
パーティションキー  
* datatype  
そのユーザーの何の情報なのかが入る．  
ソートキー  
id+datatypeでプライマリキーのような役割  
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
