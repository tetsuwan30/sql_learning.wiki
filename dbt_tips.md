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

## Generic tests 標準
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
### unique
* ユニークな項目か
### not_null
* nullでは無い項目か
* 必ず値が入っているか
### accepted_values
* 指定したいずれかの値が入っているか
* statusの項目に、'placed', 'shipped', 'completed', 'returned'のいづれかの値が入っているか
```YAML
      - name: status
        tests:
          - accepted_values:
              values: ['placed', 'shipped', 'completed', 'returned']

```

### relationships
* 指定したテーブルにも同じ項目が入っているか
* この項目を指定すれば、そのテーブルで参照することが出来るか

## Generic tests dbt_utilsを使う
* https://hub.getdbt.com/dbt-labs/dbt_utils/latest/

## Generic tests dbt_expectationsを使う
* https://hub.getdbt.com/calogica/dbt_expectations/latest/