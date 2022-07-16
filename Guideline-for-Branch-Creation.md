# ブランチ作成ガイドライン
新しくブランチを作成する際には，目的・分類が一目でわかる名前になるように作成してください．

## 目的
- 新しい機能のブランチの場合 feat-(issue_number) 例 (feat-1-create-userpage)
- バグの修正 fix-(issue_number)
- ドキュメントのみの変更 docs-(issue_number)
- 空白、フォーマット、セミコロン追加など style-(issue_number)
- 仕様に影響がないコード改善(リファクタ)refactor-(issue_number)
- パフォーマンス向上関連 perf-(issue_number)
- テスト関連 test-(issue_number)
- ビルド、補助ツール、ライブラリ関連 chore-(issue_number)
## 分類
- どの画面の機能に関係するブランチかが分かるように書く



## 例：
基本的には
```
目的-画面/内容
```
となるように作成してください．単語の区切りにはアンダーバー"_"を使用してください．

1. usage画面に，スクロールカード機能を追加するためにブランチを切る場合
```
feat-usage/add_horizontal_scrolcard
```
2. 共通コンポーネントのダイアログコンポーネントを作成した場合
```
feat-com/add_dialog_message_template
```