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
## [[dbtのテストパターン]]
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
### expression_is_true / 条件通りの結果になるか
#### モデルのテスト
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
#### カラムのテスト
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