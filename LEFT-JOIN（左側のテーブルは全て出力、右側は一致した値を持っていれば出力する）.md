### サンプルのSQL文：[members_left_join_scores](https://github.com/tetsuwan30/sql_learning/blob/main/sample_scores/05_select_teams_join_members_left_join_scores.sql)
```
SELECT
  teams.pos as team_pos
  ,teams.team_name
  ,members.id as member_id
  ,members.member_name
  ,scores.match_id
  ,scores.score
FROM
  sample_scores.teams teams
    inner join sample_scores.members members
      on teams.id = members.team_id
    left join sample_scores.scores scores
      on scores.member_id = members.id
;
```
### 出力結果

### LEFT JOIN 左側のテーブルは全て出力、右側は一致した値を持っていれば出力する
```
left join sample_scores.scores scores
      on scores.member_id = members.id
```

---
*  [[01_SQLの書き方（基本）]]に戻る