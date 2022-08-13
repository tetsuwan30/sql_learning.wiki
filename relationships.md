# relationships / 結合の確認
* 指定したテーブルにも同じ項目が入っているか
* customer_idが、customersのテーブルのidと結合できるか
```YAML
      - name: customer_id
        tests:
          - relationships:
              to: ref('customers')
              field: id

```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]