# データをSQLで見てみよう
* 続きを読む > [BigQueryでSQLを学ぶ]

# データをSQLで見てみよう
* SQLを使うと、簡単にデータを取ってくることが出来ます
* 最初は簡単なSQLを使って、Googleスプレッドシートと同じように表示します
* 基本的な使い方を学んだ後、最終的には下記のような集計結果を出します
  * チーム毎の試合の得点の集計
## BigQueryのエディタにSQLを書いて実行する
### SQL
* BigQueryのエディタ画面に、キーボードからSQLを書くことができます
* サンプルのSQL文を見てみましょう
* 例：[members](https://github.com/tetsuwan30/sql_learning/blob/7eee3ee71e3778b5a79bd156853049c8ac370751/sample_scores/03_select_members.sql)
### 基本的なSQLの書き方
* SQLは半角の英数字や記号を使って書きます
* 英字の大文字(A)と小文字(a)はどちらでも同じものとなります
* 3つの単語を使います
  * SELECT
  * FROM
  * WHERE
### membersの一覧を出力する

* SELECT

`SELECT id ,member_name ,team_id`

  * SELECTの後ろにカラム名を書きます
  * 複数の項目を出力したい時は、`,`を使って区切ります

* FROM

`FROM sample_scores.members`

  * FROMの後ろにデータセット名とテーブル名を書きます
    * `FROM `データセット名`.`テーブル名

### 一つずつテーブルの中身を見て、テーブルを集計するSQLを書こう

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
