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

### INNER JOIN 2つのテーブルを指定する
```
sample_scores.teams teams
INNER JOIN sample_scores.members members
```
* 2つのテーブルが一緒の値を持った時だけ出力します
* テーブルA` INNER JOIN `テーブルB　と書きます
* テーブルAのレコードとテーブルBのレコードをくっつけるという意味です。
* テーブル名をつなげるととても長くなるので、テーブルに別名をつけます
* テーブルA` `別名A` INNER JOIN `テーブルB` `別名B と書きます
* 例では、sample_scores.teamsをteamsという別名に、sample_scores.membersをmembersという別名にしました
* teamsでなくてもtmなどという別名でも構いません
* 自分が分かりやすいような名前をつけましょう
### ON 2つのテーブルをつなげる条件
`ON teams.id = members.team_id`
* 次にテーブルには複数のレコードがあるので、2つのテーブルのどのレコードをどうやってくっけるか、指定をします
* `ON `テーブルA.項目a` = `テーブルB.項目b と書きます
* 先ほど別名を作ったので、それを使うとさらに短く書けます
* `ON `別名A.項目a` = `別名B.項目b
* 例では、teamsのidとmembersのteam_idの項目の値が一緒だったらくっつきます

---
*  [[01_SQLの書き方（基本）]]に戻る