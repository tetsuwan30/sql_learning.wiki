# 1. 各種DBとSQLリファレンスのリンク
* BigQuery : https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=ja
* Amazon Redshift :  * https://docs.aws.amazon.com/ja_jp/redshift/latest/dg/cm_chap_SQLCommandRef.html
* MySQL : https://dev.mysql.com/doc/refman/8.0/ja/sql-statements.html
* PostgreSQL : https://www.postgresql.jp/document/14/html/sql.html
* SQLite : https://sqlite.org/lang.html
* Oracle Database : https://docs.oracle.com/cd/F19136_01/sqlrf/
* SQL Server : https://docs.microsoft.com/ja-jp/sql/t-sql/language-reference?view=sql-server-ver16
* Teradata : https://docs.teradata.com/r/F5CROmXnIH5Eflmf~Dntbg/root

- [1. 各種DBとSQLリファレンスのリンク](#1-各種dbとsqlリファレンスのリンク)
- [2. リファレンスの内容の構](#2-リファレンスの内容の構)
- [3. BigQuery](#3-bigquery)
  - [3.1. 標準SQLリファレンス](#31-標準sqlリファレンス)
    - [3.1.1. 一般資料](#311-一般資料)
  - [3.2. 式](#32-式)
    - [3.2.1. クエリ構文](#321-クエリ構文)
    - [3.2.2. SELECT ステートメント](#322-select-ステートメント)
  - [3.3. FROM 句](#33-from-句)
  - [3.4. UNNEST 演算子](#34-unnest-演算子)
    - [3.4.1. PIVOT 演算子](#341-pivot-演算子)
    - [3.4.2. UNPIVOT 演算子](#342-unpivot-演算子)
    - [3.4.3. TABLESAMPLE 演算子](#343-tablesample-演算子)
    - [3.4.4. JOIN 演算](#344-join-演算)
    - [3.4.5. WHERE 句](#345-where-句)
    - [3.4.6. GROUP BY 句](#346-group-by-句)
    - [3.4.7. HAVING 句](#347-having-句)
    - [3.4.8. ORDER BY 句](#348-order-by-句)
    - [3.4.9. QUALIFY 句](#349-qualify-句)
    - [3.4.10. WINDOW 句](#3410-window-句)
    - [3.4.11. 集合演算子](#3411-集合演算子)
    - [3.4.12. LIMIT 句と OFFSET 句](#3412-limit-句と-offset-句)
    - [3.4.13. WITH 句](#3413-with-句)
    - [3.4.14. エイリアスの使用](#3414-エイリアスの使用)
    - [3.4.15. 値テーブルの操作](#3415-値テーブルの操作)
    - [3.4.16. 付録 A: 例とサンプルデータ](#3416-付録-a-例とサンプルデータ)
- [4. Amazon Redshift](#4-amazon-redshift)
  - [4.1. Amazon Redshift SQL](#41-amazon-redshift-sql)
  - [4.2. SQL の使用](#42-sql-の使用)
  - [4.3. SQL コマンド](#43-sql-コマンド)
  - [4.4. SQL 関数リファレンス](#44-sql-関数リファレンス)
  - [4.5. 予約語](#45-予約語)
- [5. MySQL](#5-mysql)
  - [5.1. データ定義ステートメント](#51-データ定義ステートメント)
  - [5.2. データ操作ステートメント](#52-データ操作ステートメント)
  - [5.3. トランザクションステートメントおよびロックステートメント](#53-トランザクションステートメントおよびロックステートメント)
  - [5.4. レプリケーションステートメント](#54-レプリケーションステートメント)
  - [5.5. プリペアドステートメント](#55-プリペアドステートメント)
  - [5.6. 複合ステートメントの構文](#56-複合ステートメントの構文)
  - [5.7. データベース管理ステートメント](#57-データベース管理ステートメント)
  - [5.8. ユーティリティステートメント](#58-ユーティリティステートメント)
- [6. PostgreSQL](#6-postgresql)
  - [6.1. SQLの構文](#61-sqlの構文)
  - [6.2. データ定義](#62-データ定義)
  - [6.3. データ操作](#63-データ操作)
  - [6.4. 問い合わせ](#64-問い合わせ)
  - [6.5. データ型](#65-データ型)
  - [6.6. 関数と演算子](#66-関数と演算子)
  - [6.7. 型変換](#67-型変換)
  - [6.8. インデックス](#68-インデックス)
  - [6.9. 全文検索](#69-全文検索)
  - [6.10. 同時実行制御](#610-同時実行制御)
  - [6.11. 性能に関するヒント](#611-性能に関するヒント)
  - [6.12. パラレルクエリ](#612-パラレルクエリ)
- [7. SQLite](#7-sqlite)
- [8. Oracle Database](#8-oracle-database)
  - [8.1. 1 Oracle SQLの概要](#81-1-oracle-sqlの概要)
  - [8.2. 2 Oracle SQLの基本要素](#82-2-oracle-sqlの基本要素)
  - [8.3. 3 疑似列](#83-3-疑似列)
  - [8.4. 4 演算子](#84-4-演算子)
  - [8.5. 5 式](#85-5-式)
  - [8.6. 6 条件](#86-6-条件)
  - [8.7. 7 ファンクション](#87-7-ファンクション)
  - [8.8. 8 共通のSQL DDL句](#88-8-共通のsql-ddl句)
  - [8.9. 9 SQL問合せおよび副問合せ](#89-9-sql問合せおよび副問合せ)
  - [8.10. 10 SQL文: ADMINISTER KEY MANAGEMENTからALTER JAVA](#810-10-sql文-administer-key-managementからalter-java)
  - [8.11. 11 SQL文: ALTER LIBRARYからALTER SESSION](#811-11-sql文-alter-libraryからalter-session)
  - [8.12. 12 SQL文: ALTER SYNONYMからCOMMENT](#812-12-sql文-alter-synonymからcomment)
  - [8.13. 13 SQL文: CREATE COMMITからCREATE JAVA](#813-13-sql文-create-commitからcreate-java)
  - [8.14. 14 SQL文: CREATE LIBRARYからCREATE SCHEMA](#814-14-sql文-create-libraryからcreate-schema)
  - [8.15. 15 SQL文: CREATE SEQUENCEからDROP CLUSTER](#815-15-sql文-create-sequenceからdrop-cluster)
  - [8.16. 16 SQL文: DROP CONTEXTからDROP JAVA](#816-16-sql文-drop-contextからdrop-java)
  - [8.17. 17 SQL文: DROP LIBRARYからDROP SYNONYM](#817-17-sql文-drop-libraryからdrop-synonym)
  - [8.18. 18 SQL文: DROP TABLEからLOCK TABLE](#818-18-sql文-drop-tableからlock-table)
  - [8.19. 19 SQL文: MERGEからUPDATE](#819-19-sql文-mergeからupdate)
  - [8.20. A 構文図の読み方](#820-a-構文図の読み方)
  - [8.21. B SQL操作時の自動ロックと手動ロックのメカニズム](#821-b-sql操作時の自動ロックと手動ロックのメカニズム)
  - [8.22. C Oracleと標準SQL](#822-c-oracleと標準sql)
  - [8.23. D Oracleの正規表現のサポート](#823-d-oracleの正規表現のサポート)
  - [8.24. E Oracle SQLの予約語とキーワード](#824-e-oracle-sqlの予約語とキーワード)
  - [8.25. F 詳細な例](#825-f-詳細な例)
- [9. SQL Server](#9-sql-server)
- [10. Teradata](#10-teradata)
  - [10.1. SQL関数、式、および述部の概要](#101-sql関数式および述部の概要)
  - [10.2. 関数、演算子、式および述部](#102-関数演算子式および述部)
  - [10.3. 集約関数](#103-集約関数)
  - [10.4. 算術演算子/関数、三角関数、双曲線関数](#104-算術演算子関数三角関数双曲線関数)
  - [10.5. 属性関数](#105-属性関数)
  - [10.6. ビット/バイト操作関数](#106-ビットバイト操作関数)
  - [10.7. 組み込み関数](#107-組み込み関数)
  - [10.8. 比較演算子と関数](#108-比較演算子と関数)
  - [10.9. CASE式](#109-case式)
  - [10.10. ハッシュ関連の関数](#1010-ハッシュ関連の関数)
  - [10.11. 論理述部](#1011-論理述部)
  - [10.12. Null処理のための関数](#1012-null処理のための関数)
  - [10.13. 順序付き分析関数/ウィンドウ集約関数](#1013-順序付き分析関数ウィンドウ集約関数)
  - [10.14. 正規表現の関数](#1014-正規表現の関数)
  - [10.15. 文字列演算子と関数](#1015-文字列演算子と関数)
  - [10.16. ユーザー定義関数](#1016-ユーザー定義関数)
  - [10.17. 弾性TCore関数](#1017-弾性tcore関数)
  - [10.18. 表記規則](#1018-表記規則)
  - [10.19. 追加情報](#1019-追加情報)

# 2. リファレンスの内容の構
# 3. BigQuery
## 3.1. 標準SQLリファレンス
### 3.1.1. 一般資料
* データ型
* 語彙の構造と構文
* 変換規則
* 形式設定要素
* 照合の操作
## 3.2. 式
* 関数の呼び出し
* 集計関数の呼び出し
* ウィンドウ関数の呼び出し
* 演算子
* 条件式
* サブクエリ
### 3.2.1. クエリ構文
### 3.2.2. SELECT ステートメント
* SELECT *
* SELECT expression
* SELECT expression.*
* SELECT * EXCEPT
* SELECT * REPLACE
* SELECT DISTINCT
* SELECT ALL
* SELECT AS STRUCT
* SELECT AS VALUE
## 3.3. FROM 句
## 3.4. UNNEST 演算子
* UNNEST と STRUCT
* 明示的な UNNEST と暗黙的な UNNEST
* UNNEST と NULL
* UNNEST と WITH OFFSET
### 3.4.1. PIVOT 演算子
### 3.4.2. UNPIVOT 演算子
### 3.4.3. TABLESAMPLE 演算子
### 3.4.4. JOIN 演算
* [INNER] JOIN
* CROSS JOIN
* カンマクロス結合（,）
* FULL [OUTER] JOIN
* LEFT [OUTER] JOIN
* RIGHT [OUTER] JOIN
* ON 句
* USING 句
* ON と USING の等価性
* シーケンス内の結合演算
* 相関結合演算
### 3.4.5. WHERE 句
### 3.4.6. GROUP BY 句
### 3.4.7. HAVING 句
* 必須の集計
### 3.4.8. ORDER BY 句
### 3.4.9. QUALIFY 句
### 3.4.10. WINDOW 句
### 3.4.11. 集合演算子
* UNION
* INTERSECT
* EXCEPT
### 3.4.12. LIMIT 句と OFFSET 句
### 3.4.13. WITH 句
* RECURSIVE キーワード
* 非再帰 CTE
* 再帰 CTE
* CTE のルールと制約
* CTE の可視性
### 3.4.14. エイリアスの使用
* 明示的なエイリアス
* 暗黙のエイリアス
* エイリアスの可視性
* 重複するエイリアス
* 曖昧なエイリアス
* 範囲変数
### 3.4.15. 値テーブルの操作
### 3.4.16. 付録 A: 例とサンプルデータ
* GROUP BY 句
* UNION
* INTERSECT
* EXCEPT
# 4. Amazon Redshift
## 4.1. Amazon Redshift SQL
## 4.2. SQL の使用
## 4.3. SQL コマンド
## 4.4. SQL 関数リファレンス
## 4.5. 予約語
# 5. MySQL
## 5.1. データ定義ステートメント
## 5.2. データ操作ステートメント
## 5.3. トランザクションステートメントおよびロックステートメント
## 5.4. レプリケーションステートメント
## 5.5. プリペアドステートメント
## 5.6. 複合ステートメントの構文
## 5.7. データベース管理ステートメント
## 5.8. ユーティリティステートメント
# 6. PostgreSQL
## 6.1. SQLの構文
* 4.1. 字句の構造
* 4.2. 評価式
* 4.3. 関数呼び出し
## 6.2. データ定義
* 5.1. テーブルの基本
* 5.2. デフォルト値
* 5.3. 生成列
* 5.4. 制約
* 5.5. システム列
* 5.6. テーブルの変更
* 5.7. 権限
* 5.8. 行セキュリティポリシー
* 5.9. スキーマ
* 5.10. 継承
* 5.11. テーブルのパーティショニング
* 5.12. 外部データ
* 5.13. その他のデータベースオブジェクト
* 5.14. 依存関係の追跡
## 6.3. データ操作
* 6.1. データの挿入
* 6.2. データの更新
* 6.3. データの削除
* 6.4. 更新された行のデータを返す
## 6.4. 問い合わせ
* 7.1. 概要
* 7.2. テーブル式
* 7.3. 選択リスト
* 7.4. 問い合わせの結合(UNION, INTERSECT, EXCEPT)
* 7.5. 行の並べ替え(ORDER BY)
* 7.6. LIMITとOFFSET
* 7.7. VALUESリスト
* 7.8. WITH問い合わせ（共通テーブル式）
## 6.5. データ型
* 8.1. 数値データ型
* 8.2. 通貨型
* 8.3. 文字型
* 8.4. バイナリ列データ型
* 8.5. 日付/時刻データ型
* 8.6. 論理値データ型
* 8.7. 列挙型
* 8.8. 幾何データ型
* 8.9. ネットワークアドレス型
* 8.10. ビット列データ型
* 8.11. テキスト検索に関する型
* 8.12. UUID型
* 8.13. XML型
* 8.14. JSONデータ型
* 8.15. 配列
* 8.16. 複合型
* 8.17. 範囲型
* 8.18. ドメイン型
* 8.19. オブジェクト識別子データ型
* 8.20. pg_lsn 型
* 8.21. 疑似データ型
## 6.6. 関数と演算子
* 9.1. 論理演算子
* 9.2. 比較関数および演算子
* 9.3. 算術関数と演算子
* 9.4. 文字列関数と演算子
* 9.5. バイナリ文字列関数と演算子
* 9.6. ビット文字列関数と演算子
* 9.7. パターンマッチ
* 9.8. データ型書式設定関数
* 9.9. 日付/時刻関数と演算子
* 9.10. 列挙型サポート関数
* 9.11. 幾何関数と演算子
* 9.12. ネットワークアドレス関数と演算子
* 9.13. テキスト検索関数と演算子
* 9.14. UUID関数
* 9.15. XML関数
* 9.16. JSON関数と演算子
* 9.17. シーケンス操作関数
* 9.18. 条件式
* 9.19. 配列関数と演算子
* 9.20. 範囲／多重範囲関数と演算子
* 9.21. 集約関数
* 9.22. ウィンドウ関数
* 9.23. 副問い合わせ式
* 9.24. 行と配列の比較
* 9.25. 集合を返す関数
* 9.26. システム情報関数と演算子
* 9.27. システム管理関数
* 9.28. トリガ関数
* 9.29. イベントトリガ関数
* 9.30. 統計情報関数
## 6.7. 型変換
* 10.1. 概要
* 10.2. 演算子
* 10.3. 関数
* 10.4. 値の格納
* 10.5. UNION、CASEおよび関連する構文
* 10.6. SELECT出力列
## 6.8. インデックス
* 11.1. 序文
* 11.2. インデックスの種類
* 11.3. 複数列インデックス
* 11.4. インデックスとORDER BY
* 11.5. 複数のインデックスの組み合わせ
* 11.6. 一意インデックス
* 11.7. 式に対するインデックス
* 11.8. 部分インデックス
* 11.9. インデックスオンリースキャンとカバリングインデックス
* 11.10. 演算子クラスと演算子族
* 11.11. インデックスと照合順序
* 11.12. インデックス使用状況の検証
## 6.9. 全文検索
* 12.1. 導入
* 12.2. テーブルとインデックス
* 12.3. テキスト検索の制御
* 12.4. 追加機能
* 12.5. パーサ
* 12.6. 辞書
* 12.7. 設定例
* 12.8. テキスト検索のテストとデバッグ
* 12.9. GINおよびGiSTインデックス種類
* 12.10. psqlサポート
* 12.11. 制限事項
## 6.10. 同時実行制御
* 13.1. 序文
* 13.2. トランザクションの分離
* 13.3. 明示的ロック
* 13.4. アプリケーションレベルでのデータの一貫性チェック
* 13.5. 警告
* 13.6. ロックとインデックス
## 6.11. 性能に関するヒント
* 14.1. EXPLAINの利用
* 14.2. プランナで使用される統計情報
* 14.3. 明示的なJOIN句でプランナを制御する
* 14.4. データベースへのデータ投入
* 14.5. 永続性がない設定
## 6.12. パラレルクエリ
* 15.1. パラレルクエリはどのように動くのか
* 15.2. どのような時にパラレルクエリは使用できるのか？
* 15.3. パラレルプラン
* 15.4. パラレル安全
# 7. SQLite
* aggregate functions
* ALTER TABLE
* ANALYZE
* ATTACH DATABASE
* BEGIN TRANSACTION
* comment
* COMMIT TRANSACTION
* core functions
* CREATE INDEX
* CREATE TABLE
* CREATE TRIGGER
* CREATE VIEW
* CREATE VIRTUAL TABLE
* date and time functions
* DELETE
* DETACH DATABASE
* DROP INDEX
* DROP TABLE
* DROP TRIGGER
* DROP VIEW
* END TRANSACTION
* EXPLAIN
* expression
* INDEXED BY
* INSERT
* keywords
* ON CONFLICT clause
* PRAGMA
* REINDEX
* RELEASE SAVEPOINT
* REPLACE
* RETURNING clause
* ROLLBACK TRANSACTION
* SAVEPOINT
* SELECT
* UPDATE
* UPSERT
* VACUUM
* WITH clause
# 8. Oracle Database
## 8.1. 1 Oracle SQLの概要
## 8.2. 2 Oracle SQLの基本要素
## 8.3. 3 疑似列
## 8.4. 4 演算子
## 8.5. 5 式
## 8.6. 6 条件
## 8.7. 7 ファンクション
## 8.8. 8 共通のSQL DDL句
## 8.9. 9 SQL問合せおよび副問合せ
## 8.10. 10 SQL文: ADMINISTER KEY MANAGEMENTからALTER JAVA
## 8.11. 11 SQL文: ALTER LIBRARYからALTER SESSION
## 8.12. 12 SQL文: ALTER SYNONYMからCOMMENT
## 8.13. 13 SQL文: CREATE COMMITからCREATE JAVA
## 8.14. 14 SQL文: CREATE LIBRARYからCREATE SCHEMA
## 8.15. 15 SQL文: CREATE SEQUENCEからDROP CLUSTER
## 8.16. 16 SQL文: DROP CONTEXTからDROP JAVA
## 8.17. 17 SQL文: DROP LIBRARYからDROP SYNONYM
## 8.18. 18 SQL文: DROP TABLEからLOCK TABLE
## 8.19. 19 SQL文: MERGEからUPDATE
## 8.20. A 構文図の読み方
## 8.21. B SQL操作時の自動ロックと手動ロックのメカニズム
## 8.22. C Oracleと標準SQL
## 8.23. D Oracleの正規表現のサポート
## 8.24. E Oracle SQLの予約語とキーワード
## 8.25. F 詳細な例
# 9. SQL Server
* BULK INSERT (Transact-SQL)
* SELECT (Transact-SQL)
* DELETE (Transact-SQL)
* UPDATE (Transact-SQL)
* INSERT (Transact-SQL)
* UPDATETEXT (Transact-SQL)
* MERGE (Transact-SQL)
* WRITETEXT (Transact-SQL)
* READTEXT (Transact-SQL)
* FROM (Transact-SQL)
* Hints (Transact-SQL)
* OPTION Clause (Transact-SQL)
* OUTPUT Clause (Transact-SQL)
* Search Condition (Transact-SQL)
* Table Value Constructor (Transact-SQL)
* TOP (Transact-SQL)
* WHERE (Transact-SQL)
* WITH common_table_expression (Transact-SQL)
# 10. Teradata
## 10.1. SQL関数、式、および述部の概要
## 10.2. 関数、演算子、式および述部
## 10.3. 集約関数
## 10.4. 算術演算子/関数、三角関数、双曲線関数
## 10.5. 属性関数
## 10.6. ビット/バイト操作関数
## 10.7. 組み込み関数
## 10.8. 比較演算子と関数
## 10.9. CASE式
## 10.10. ハッシュ関連の関数
## 10.11. 論理述部
## 10.12. Null処理のための関数
## 10.13. 順序付き分析関数/ウィンドウ集約関数
## 10.14. 正規表現の関数
## 10.15. 文字列演算子と関数
## 10.16. ユーザー定義関数
## 10.17. 弾性TCore関数
## 10.18. 表記規則
## 10.19. 追加情報