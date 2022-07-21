### サンプルのSQL文：[scores_join_members](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/04_select_scores_join_members.sql)
* チーム毎のメンバーの一覧を出力する
```
SELECT
  teams.pos AS team_pos
  ,teams.team_name
  ,members.id AS member_id
  ,members.member_name
FROM
  sample_scores.teams teams
  INNER JOIN sample_scores.members members
     ON teams.id = members.team_id
;
```
### 出力結果
| team_pos | team_name | member_id | member_name |
| --- | --- | --- | --- |
| 10 | ねこさんチーム | 1 | チャトラ |
| 10 | ねこさんチーム | 2 | クロ |
| 20 | いぬさんチーム | 3 | ワンタ |
| 20 | いぬさんチーム | 4 | ブッチ |
| 30 | ぶたさんチーム | 5 | カツ |

### INNER JOIN
```
INNER JOIN sample_scores.members members
   ON teams.id = members.team_id
```

テーブル名に別名をつける