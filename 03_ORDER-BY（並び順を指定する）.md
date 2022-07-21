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
