* 確認したバージョン
```sh
% dbt --version
Core:
  - installed: 1.2.0
  - latest:    1.2.0 - Up to date!
Plugins:
  - bigquery: 1.2.0 - Up to date!
```
- [1. dbt CLI](#1-dbt-cli)
  - [1.1. インストール](#11-インストール)
  - [1.2. ざっくりとした使い方](#12-ざっくりとした使い方)
  - [1.3. フォルダ・ファイルの構成](#13-フォルダファイルの構成)
- [2. テスト](#2-テスト)
  - [2.1. dbtのテストパターン](#21-dbtのテストパターン)
  - [2.2. Generic tests](#22-generic-tests)
  - [2.3. Singular tests](#23-singular-tests)

# 1. dbt CLI
* インストールして使用するCoummunity版のツール

## 1.1. インストール
* ドキュメント
    * https://docs.getdbt.com/dbt-cli/install/overview

## 1.2. ざっくりとした使い方
```sh
% dbt --version                 # dbtのインストールされたバージョンを確認する
% dbt init [プロジェクトフォルダ]   # 初期セットアップ 
% cd [プロジェクトフォルダ]         # 作成したプロジェクトフォルダの中に入る
% dbt debug                     # 設定ファイル通りにデータベースに接続できるかチャックする
% dbt deps                      # 追加設定したパッケージを取り込む
% dbt run                       # モデルを作成する
% dbt test                      # 作成したモデルをテストする
```

## 1.3. フォルダ・ファイルの構成
```
.
├─ .dbt
│  └─ profiles.yml        # 設定ファイル
└─ プロジェクトフォルダ
   ├─ dbt_project.yml     # プロジェクトの設定ファイル
   ├─ analyses
   ├─ dbt_packages        # 追加でインストールしたパッケージを格納するフォルダ
   ├─ logs                # 実行したログが出力されるフォルダ
   ├─ macros              # SQLで使うマクロを保存するフォルダ
   ├─ models              # モデルのスキーマやSQLを保存するフォルダ
   │  ├─ schema.yml       # モデルのスキーマを設定するファイル、テストも書く
   │  └─ hogehoge.sql     # モデルのSQLを書くファイル
   ├─ seeds               # インポートするCSVファイルを保存するフォルダ
   ├─ snapshots           # スナップショットを保存するフォルダ
   ├─ target              # モデルやテストで作成したSQLを保存するフォルダ
   └─ tests               # テスト用のSQLを保存するフォルダ
```  
# 2. テスト
* dbtを使って、モデルのテストを行う
    * Generic testsとSingular testsがある
* ドキュメント
    * https://docs.getdbt.com/docs/building-a-dbt-project/tests

## 2.1. dbtのテストパターン
* モデルやカラムごとに行いたいテストパターンをまとめました
    * [[dbtのテストパターン]]
## 2.2. Generic tests
* ./models/schema.yml にテストしたい内容を記載する
    * 標準の機能を使う
    * dbt_utilsを使う
        * https://hub.getdbt.com/dbt-labs/dbt_utils/latest/
    * dbt_expectationsを使う
        * https://hub.getdbt.com/calogica/dbt_expectations/latest/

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
## 2.3. Singular tests
* testsフォルダにテスト用のSQLを書く
