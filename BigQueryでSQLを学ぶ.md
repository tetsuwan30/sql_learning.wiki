* [[誰でも分かるデータの話]] < 前の記事を読む

# データをSQLで見てみよう
* SQLを使うと、簡単にデータを取ってくることが出来ます
* 最初は簡単なSQLを使って、Googleスプレッドシートと同じように表示します
* 基本的な使い方を学んだ後、最終的には下記のような集計結果を出します
  * チーム毎の試合の得点の集計
## 基本的なSQLの書き方（SELECT/FROM）
### サンプルのSQL文：[members](https://github.com/tetsuwan30/sql_learning/blob/7eee3ee71e3778b5a79bd156853049c8ac370751/sample_scores/03_select_members.sql)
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
| 1 | home | 1 |

### SELECT
* `SELECT id ,member_name ,team_id`
* SELECTの後ろにカラム名を書きます
* 複数の項目を出力したい時は、`,`を使って区切ります
### FROM
* `FROM sample_scores.members`
* FROMの後ろにデータセット名とテーブル名を書きます
* `FROM `データセット名`.`テーブル名
### 文法
* SQLは半角の英数字や記号を使って書きます
* 英字の大文字(A)と小文字(a)はどちらでも同じものとなります

## BigQueryのエディタにSQLを書いて実行する
* BigQueryのエディタ画面に、キーボードからSQLを書くことができます
## 条件を指定して抽出する（WHERE）



* SQLの中身

## 1つのテーブルを見てみる
* 基本のSQL

## テーブルを指定する
* FROM

## 条件を指定する
* WHERE
* AND
* OR

## 出力する列を選ぶ
* SELECT
* 複数の列を出力する
* ,

## 並び順を変えてみる
* ORDER BY

## 項目ごとに集計する
* GROUP BY
* 複数の項目ごとに集計する
* ,

## 合計する
* SUM()

## カウントする
* COUNT()

## 同じものは1つでカウントする
* COUNT(DISTINCT )

## 2つのテーブルを見てみる

## 項目にテーブル名をつける
## テーブル名に別名をつける

* 基本のSQL
* SELECT
* FROM
* WHERE

* テーブルを指定する
* FROM

* 条件を指定する
* WHERE
* AND
* OR
