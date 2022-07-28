### サンプルのSQL文：[members](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/03_select_members.sql)


* membersの一覧を出力する
```
SELECT
  id
  ,member_name
  ,team_id
FROM 
  sample_scores.members
;
```
### 出力結果
| id | member_name | team_id |
| --- | --- | --- |
|  1 | チャトラ | 1 |
|  2 | クロ | 1 |
|  3 | ワンタ | 2 |
|  4 | ブッチ | 2 |
|  5 | カツ | 3 |
### SELECT 項目を選ぶ
```
SELECT
  id
  ,member_name
  ,team_id
```
* 出力したい項目を選ぶ(SELECT)ために書きます
* SELECTの後ろにカラム名を書きます
* 複数の項目を出力したい時は、`,`を使って区切ります
### FROM テーブルから取ってくる
```
FROM 
  sample_scores.members
```
* 出力をどのテーブルから(FROM)取ってくるか分かるように書きます
* FROMの後ろにデータセット名とテーブル名を書きます
  * `FROM `データセット名`.`テーブル名
### SQLの文法
* SQLは半角の英数字や記号を使って書きます
* 英字の大文字(A)と小文字(a)はどちらでも同じものとなります
* 改行はあってもなくても動きますが、改行を入れると読みやすくなります