# カラム

|No.|テスト事項|機能|書き方|
| ---- | ---- | ---- | ---- |
|1| ユニークな項目か |標準| [[unique]] |
|2| 必ず値が入っているか |標準| [[not_null]] |
|3| 他のテーブルと結合できるか |標準| [[relationships]] |
|4| 指定した値が入っているか |標準| [[accepted_values]] |
|5| 指定した値が入っていないか | dbt_utils | [[not_accepted_values]] |
|6| 条件通りの結果になるか | dbt_utils | [[expression_is_true]] |

# モデル

|No.|テスト事項|機能|書き方|
| ---- | ---- | ---- | ---- |
|1| 他のモデルと、モデルの行数が同じか | dbt_utils | [[equal_rowcount]] |
|2| 他のモデルより、モデルの行数が少ないか | dbt_utils | [[fewer_rows_than]] |
|3| 他のモデルと、共通の項目になっているか | dbt_utils | [[equality]] |
|4| 条件通りの結果になるか | dbt_utils | [[expression_is_true]] |
---
* [[dbt_tips]]