* [[誰でも分かるデータの話]] < 前の記事を読む

# データをSQLで見てみよう
* SQLを使うと、簡単にデータを取ってくることが出来ます
* 最初は簡単なSQLを使って、Googleスプレッドシートと同じように表示します
* 基本的な使い方を学んだ後、最終的には下記のような集計結果を出します
  * チーム毎の試合の得点の集計
## BigQueryのエディタにSQLを書いて実行する
* BigQueryのエディタ画面に、キーボードからSQLを書くことができます

## 基本的なSQLの書き方（SELECT/FROM）
### サンプルのSQL文：[members](sample_scores/03_select_members.sql)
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
| 1 | ねこさん | 1 |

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

## 条件を指定して抽出する（WHERE）
### サンプルのSQL文：[matches](sample_scores/06_select_matches.sql)
* matchesの一覧を期間を指定して出力する
```
SELECT
  id
  ,match_on
FROM
  sample_scores.matches matches
WHERE
  match_on >= '2022-06-01'
;
```
### 出力結果
| id | match_on |
| --- | --- |
| 1 | 2022-06-01 |

### WHERE どのあたりを取ってくるか
```
WHERE
  match_on >= '2022-06-01'
```
* テーブルのどのあたりから(WHERE)取ってくるか条件を書きます
* 値を比較する
  * テーブルにある項目を値で比較します
    * 項目名` >= `値
    * `>=` は、値以上の意味の演算子となります
### 比較する演算子
* 比較する演算子は色々とあります
  * `=` 同じ
  * `<>` 違う
  * `>` より大きい
  * `>=` 以上
  * `<=` 以下
  * `<` より小さい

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
