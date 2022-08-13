* dbtのTips
* 確認したバージョン
```sh
% dbt --version
Core:
  - installed: 1.2.0
  - latest:    1.2.0 - Up to date!
Plugins:
  - bigquery: 1.2.0 - Up to date!
```

# フォルダ・ファイルの構成
* .dbt
  * profiles.yml
    設定ファイル
* プロジェクトフォルダ
  * dbt_project.yml
    プロジェクトの設定ファイル
  * analyses
  * dbt_packages
    追加でインストールしたパッケージを格納するフォルダ
  * logs
    実行したログが出力されるフォルダ
  * macros
    SQLで使うマクロを保存するフォルダ
  * models
    モデルのスキーマやSQLを保存するフォルダ
    * schema.yml
      モデルのスキーマを設定するファイル、テストも書く
    * hogehoge.sql
      モデルのSQLを書くファイル
  * seeds
    インポートするCSVファイルを保存するフォルダ
  * snapshots
    スナップショットを保存するフォルダ
  * target
    モデルやテストで作成したSQLを保存するフォルダ
  * tests
    テスト用のSQLを保存するフォルダ
# dbt CLI
```sh
% dbt --version
% dbt init [プロジェクトフォルダ]
% dbt debug
% dbt deps
% dbt run
% dbt test
```
# テスト
* dbtを使って、モデルのテストを行う
* [Tests](https://docs.getdbt.com/docs/building-a-dbt-project/tests)
* Singular testsとGeneric testsがある
## Singular tests
* testsフォルダにテスト用のSQLを書く

## Generic tests
* schema.ymlでテストしたいものに書く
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
## 標準の機能を使う
### unique / ユニークな項目か
### not_null / 必ず値が入っているか
### accepted_values / 指定したいずれかの値が入っているか
* statusの項目に、'placed', 'shipped', 'completed', 'returned'のいづれかの値が入っているか
```YAML
      - name: status
        tests:
          - accepted_values:
              values: ['placed', 'shipped', 'completed', 'returned']

```
### relationships / 結合の確認
* 指定したテーブルにも同じ項目が入っているか
* customer_idが、customersのテーブルのidと結合できるか
```YAML
      - name: customer_id
        tests:
          - relationships:
              to: ref('customers')
              field: id

```

## dbt_utilsを使う
* https://hub.getdbt.com/dbt-labs/dbt_utils/latest/

### [equal_rowcount](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#equal_rowcount-source)
### [fewer_rows_than](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#fewer_rows_than-source)
### [equality](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#equality-source)
### [expression_is_true](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#expression_is_true-source)
### [recency](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#recency-source)
### [at_least_one](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#at_least_one-source)
### [not_constant](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#not_constant-source)
### [cardinality_equality](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#cardinality_equality-source)
### [unique_where](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#unique_where-source)
### [not_null_where](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#not_null_where-source)
### [not_null_proportion](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#not_null_proportion-source)
### [relationships_where](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#relationships_where-source)
### [mutually_exclusive_ranges](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#mutually_exclusive_ranges-source)
### [unique_combination_of_columns](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#unique_combination_of_columns-source)
### [accepted_range](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/#accepted_range-source)

## dbt_expectationsを使う
* https://hub.getdbt.com/calogica/dbt_expectations/latest/