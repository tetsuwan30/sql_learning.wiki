### サンプルのSQL文：[teams](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/02_select_teams.sql)
* teamsの一覧を期間を指定して出力する
```
SELECT
  pos
  ,id
  ,team_name
FROM
  sample_scores.teams
ORDER BY
  pos
;
```
### 出力結果
| pos | id | team_name |
| --- | --- | --- |
| 10 | 1 | ねこさんチーム |
| 20 | 2 | いぬさんチーム |
| 30 | 3 | ぶたさんチーム |
### ORDER BY 並び順を指定する
```
ORDER BY
  pos
```
* 並び順（ORDER）を決めます
---
*  [[01_SQLの書き方（基本）]]に戻る