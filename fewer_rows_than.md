### fewer_rows_than / 他のモデルより、モデルの行数が少ないか
#### モデルのテスト
* そのモデルが他のモデルより少ないレコード数か？
```YAML
models:
  - name: model_name
    tests:
      - dbt_utils.fewer_rows_than:
          compare_model: ref('other_table_name')
```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]