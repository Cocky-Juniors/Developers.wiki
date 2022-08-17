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

|id|datatype|datavalue|datavalues|
|--|--|--|--|
|PK|SK|GSI1-PK|GSI2-PK|
|{user_id}|mailAddress|{user_mail}||
|{user_id}|password|{user_pass}||
|{user_id}|userName|{user_name}||
|{user_id}|hostFlag|{hostflag}||
|{user_id}|userImage|{user_img}||
|{user_id}|communityId|{com_id}||
|{user_id}|applicationTask||{task_id[1], task_id[2], ... , task_id[n]}|
|{user_id}|progressionTask||{task_id[1], task_id[2], ... , task_id[n]}|
|{user_id}|completionTask||{task_id[1], task_id[2], ... , task_id[n]}|
|{community_id}|communityName|{com_name}||

### tasks_data
|id|datatype|datavalue|communityName|
|--|--|--|--|
|PK|SK|GSI1-PK|GSI2-PK|
|{task_id}||||
|{task_id}||||
|{task_id}||||
|{task_id}||||
|{task_id}||||