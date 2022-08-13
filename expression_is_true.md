# expression_is_true / 条件通りの結果になるか
## モデルのテスト
* 全てのレコードで確認
    * col_a + col_b = totalになるか
```YAML
models:
  - name: model_name
    tests:
      - dbt_utils.expression_is_true:
          expression: "col_a + col_b = total"
```
* 条件に該当するレコードだけ確認する
    * col_a + col_b = totalになるか
    * 2018/12/31以降にできたレコード
```YAML
models:
  - name: model_name
    tests:
      - dbt_utils.expression_is_true:
          expression: "col_a + col_b = total"
          condition: "created_at > '2018-12-31'"
```
## カラムのテスト
* カラムごとにテストをすることもできる
* モデルと同じように下記の2つの確認方法がある
    * そのカラムの全てのレコードで確認する
    * そのカラムの条件に該当するレコードだけ確認する
```YAML
models:
    - name: model_name
      columns:
        - name: col_a
          tests:
            - dbt_utils.expression_is_true:
                expression: '>= 1'
        - name: col_b
          tests:
            - dbt_utils.expression_is_true:
                expression: '= 1'
                condition: col_a = 1
```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]