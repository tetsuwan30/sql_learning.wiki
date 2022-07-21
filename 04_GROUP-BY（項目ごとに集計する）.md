### サンプルのSQL文：[scores](sample_scores/01_select_scores.sql)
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
| 1 | 25 | 5 | 2 |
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
* 出力したい項目を選ぶ(SELECT)ために書きます
* SELECTの後ろにカラム名を書きます
* 複数の項目を出力したい時は、`,`を使って区切ります
### FROM テーブルから取ってくる
```
FROM 
  sample_scores.members
```
* 出力をどのテーブルから(FROM)取ってくるか分かるように書きます
* FROMの後ろにデータセット名とテーブル名を書きます
  * `FROM `データセット名`.`テーブル名
### SQLの文法
* SQLは半角の英数字や記号を使って書きます
* 英字の大文字(A)と小文字(a)はどちらでも同じものとなります
* 改行はあってもなくても動きますが、改行を入れると読みやすくなります