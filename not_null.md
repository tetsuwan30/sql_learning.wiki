# not_null / 必ず値が入っているか

```yaml
version: 2

models:
  - name: teams_all
    description: "teams all"
    columns:
      - name: pos
        description: "list postion"
        tests:
          - not_null
      - name: id
        description: "team id"
        tests:
          - unique
          - not_null
```
---
* [[dbtのテストパターン]]
* [[dbt_tips]]