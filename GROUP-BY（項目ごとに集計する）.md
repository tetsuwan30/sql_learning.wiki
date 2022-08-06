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
| --------- | --------- | ----------- | ------------------ |
| 1         | 115       | 9           | 8                  |
| 2         | 100       | 10          | 10                 |
| 3         | 95        | 8           | 7                  |
| 4         | 65        | 5           | 4                  |
| 5         | 55        | 3           | 3                  |
### GROUP BY グループごとにまとめる
```
GROUP BY
  member_id
```
* 指定した項目をグループとして（GROUP BY）集計します
* その項目を持つ複数のレコードが一つのグループになります
* 例では、member_idごとにグループにします
* 同じmember_idであれば、複数のレコードが一つのグループです
* 同じグループであれば、他の項目も合計（SUM）や何個あるか（COUNT）集計ができます
### SUM 合計する
`SUM(score) AS score_sum`
* 同じグループの複数のレコードの特定の項目を合計します（SUM）
* 合計したい項目は数値を指定してください
* `SUM(`項目名`)`というように書きます
* `AS `別の名前 という風に項目に新しい名前をつけます
* 例では、scoreの合計を集計し、score_sumという新しい名前をつけています
### COUNT 数える
`COUNT(match_id) AS match_count`
* 同じグループの複数のレコードの特定の項目の数を数えます（COUNT）
* そのグループのレコードの行数と同じになります
* `COUNT(`項目名`)`というように書きます
### DISTINCT 重複を除いて数える
`COUNT(DISTINCT match_id) AS match_unique_count`
* 同じグループの複数のレコードの特定の項目の値を重複を除いて（DISTINCT）数えます（COUNT）
* 項目の値が同じだったら、複数レコードあったとしても、1件として数えます
* `COUNT(DISTINCT `項目名`)`というように書きます

---
*  [[01_SQLの書き方（基本）]]に戻る