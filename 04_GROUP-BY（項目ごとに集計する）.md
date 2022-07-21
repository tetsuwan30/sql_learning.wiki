### サンプルのSQL文：[scores](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/01_select_scores.sql)
* scoresの一覧を出力する
```
SELECT
  member_id
  ,SUM(score) AS score_sum
  ,COUNT(match_id) AS match_count
  ,COUNT(DISTINCT match_id) AS match_unique_count
FROM
  sample_scores.scores
GROUP BY
  member_id
;
```
### 出力結果
| member_id | score_sum | match_count | match_unique_count |
| --- | --- | --- | --- |
| 1 | 20 | 2 | 2 |
| 2 | 20 | 2 | 2 |
| 3 | 30 | 1 | 1 |
### GROUP BY グループごとにまとめる
```
GROUP BY
  member_id
```
### SUM 合計する
```

```

項目にテーブル名をつける

### COUNT 数える
```

```
### DISTINCT 重複を除いて数える
```

```