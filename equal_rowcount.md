### equal_rowcount / 他のモデルと、モデルの行数が同じか
#### モデルのテスト
* そのモデルが他のモデルとおなじレコード数か？
```YAML
models:
  - name: model_name
    tests:
      - dbt_utils.equal_rowcount:
          compare_model: ref('other_table_name')
```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]