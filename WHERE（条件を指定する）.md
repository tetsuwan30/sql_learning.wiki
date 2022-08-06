### サンプルのSQL文：[matches](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/06_select_matches.sql)
* matchesの一覧を期間を指定して出力する
```
SELECT
  id
  ,match_on
FROM
  sample_scores.matches
WHERE
  match_on >= '2022-06-01'
;
```
### 出力結果
| id  | match_on   |
| --- | ---------- |
| 7   | 2022-06-01 |
| 8   | 2022-06-13 |
| 9   | 2022-06-22 |
| 10  | 2022-06-23 |
| 11  | 2022-06-24 |
| 12  | 2022-06-30 |
| 13  | 2022-08-11 |
| 14  | 2022-08-17 |
| 15  | 2022-08-23 |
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

---
*  [[01_SQLの書き方（基本）]]に戻る