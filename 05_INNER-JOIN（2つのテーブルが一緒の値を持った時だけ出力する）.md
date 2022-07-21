### サンプルのSQL文：[scores_join_members](sample_scores/04_select_scores_join_members.sql)
* scoresとmembersのテーブルをくっつける
```
SELECT
  teams.pos as team_pos
  ,teams.team_name
  , members.id as member_id
  , members.member_name
FROM
  sample_scores.teams teams
  inner join sample_scores.members members
     on teams.id = members.team_id
;
```
### 出力結果
| member_id | score_sum | match_count | match_unique_count |
| --- | --- | --- | --- |
| 1 | 25 | 5 | 2 |
### GROUP BY グループごとにまとめる
```
GROUP BY
  member_id
```
### SUM 合計する
```

```

テーブル名に別名をつける