# カラム

|No.|分類|テスト事項|機能|書き方|
| ---- | ---- | ---- | ---- | ---- |
|1|値の確認| ユニークな項目か |標準| [[unique]] |
|2|値の確認| 必ず値が入っているか |標準| [[not_null]] |
|3|値の確認| 指定した値が入っているか |標準| [[accepted_values]] |
|4|値の確認| 指定した値が入っていないか | dbt_utils | [[not_accepted_values]] |
|5|値の確認| 値が指定した範囲内に入っているか | dbt_utils | [[accepted_range]] |
|6|値の確認| 条件通りの結果になるか | dbt_utils | [[expression_is_true]] |
|7|列の確認| 他のテーブルと結合できるか |標準| [[relationships]] |

# モデル

|No.|分類|テスト事項|機能|書き方|
| ---- | ---- | ---- | ---- | ---- |
|1|行の確認| 他のモデルと、モデルの行数が同じか | dbt_utils | [[equal_rowcount]] |
|2|行の確認| 他のモデルより、モデルの行数が少ないか | dbt_utils | [[fewer_rows_than]] |
|3|列の確認| 他のモデルと、共通の項目になっているか | dbt_utils | [[equality]] |
|4|列の確認| 指定された項目が入っているかj| dbt_expectations | [[expect_table_columns_to_contain_set]] |
|5|列の確認| 指定された項目が入っていないか | dbt_expectations | [[expect_table_columns_to_not_contain_set]] |
|6|列の確認| 指定された項目と一致しているか | dbt_expectations | [[expect_table_columns_to_match_ordered_list]] |
|7|列の確認| 列数があっているか | dbt_expectations | [[expect_table_column_count_to_equal]] |
|8|値の確認| 条件通りの結果になるか | dbt_utils | [[expression_is_true]] |

---
* [[dbt_tips]]