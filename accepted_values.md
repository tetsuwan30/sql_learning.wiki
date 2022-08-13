# accepted_values / 指定したいずれかの値が入っているか
* statusの項目に、'placed', 'shipped', 'completed', 'returned'のいづれかの値が入っているか
```YAML
      - name: status
        tests:
          - accepted_values:
              values: ['placed', 'shipped', 'completed', 'returned']

```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]