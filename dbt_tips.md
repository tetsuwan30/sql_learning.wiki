# dbtのTips
* 確認したバージョン
```
% dbt --version
Core:
  - installed: 1.2.0
  - latest:    1.2.0 - Up to date!
Plugins:
  - bigquery: 1.2.0 - Up to date!
```

[TOC]
## フォルダ・ファイルの構成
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
## dbt CLI
```
% dbt --version
% dbt init [プロジェクトフォルダ]
% dbt debug
% dbt deps
% dbt run
% dbt test
```
