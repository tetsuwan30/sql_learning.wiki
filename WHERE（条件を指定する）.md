### サンプルのSQL文：[matches](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/06_select_matches.sql)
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
| 2 | 2022-06-13 |
| 3 | 2022-06-22 |
| 4 | 2022-06-23 |
| 5 | 2022-06-24 |
| 6 | 2022-06-30 |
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