### サンプルのSQL文：[matches_between](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/06_select_matches_between.sql)
* matchesの一覧を期間を指定して出力する
```
SELECT
  id
FROM
  sample_scores.matches matches
WHERE
  match_on BETWEEN '2022-06-01' and '2022-06-30'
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
### BETWEEN 範囲を指定する
`match_on >= '2022-06-01'`
* テーブルのどの間から(BETWEEN)取ってくるか条件を書きます
---
*  [[01_SQLの書き方（基本）]]に戻る