### equality / 複数の項目による結合の確認
#### モデルのテスト
* 指定したテーブルにも同じ項目が入っているか
* relationshipsは1つの項目だけだが、equalityは複数の項目による結合を確認できる
```YAML
models:
  - name: model_name
    tests:
      - dbt_utils.equality:
          compare_model: ref('other_table_name')
          compare_columns:
            - first_column
            - second_column
```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]