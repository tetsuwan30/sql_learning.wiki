# 1. 各種DBとSQLリファレンスのリンク
* BigQuery : https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=ja
* Amazon Redshift :  * https://docs.aws.amazon.com/ja_jp/redshift/latest/dg/cm_chap_SQLCommandRef.html
* MySQL : https://dev.mysql.com/doc/refman/8.0/ja/sql-statements.html
* PostgreSQL : https://www.postgresql.jp/document/14/html/sql.html
* SQLite : https://sqlite.org/lang.html
* Oracle Database : https://docs.oracle.com/cd/F19136_01/sqlrf/
* SQL Server : https://docs.microsoft.com/ja-jp/sql/t-sql/language-reference?view=sql-server-ver16
* Teradata : https://docs.teradata.com/r/Q2WMXTJqoL~jEeVmyxK6Cg/root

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
  - [8.1. Oracle SQLの概要](#81-oracle-sqlの概要)
  - [8.2. Oracle SQLの基本要素](#82-oracle-sqlの基本要素)
  - [8.3. 疑似列](#83-疑似列)
  - [8.4. 演算子](#84-演算子)
  - [8.5. 式](#85-式)
  - [8.6. 条件](#86-条件)
  - [8.7. ファンクション](#87-ファンクション)
  - [8.8. 共通のSQL DDL句](#88-共通のsql-ddl句)
  - [8.9. SQL問合せおよび副問合せ](#89-sql問合せおよび副問合せ)
  - [8.10. SQL文: ADMINISTER KEY MANAGEMENTからALTER JAVA](#810-sql文-administer-key-managementからalter-java)
  - [8.11. SQL文: ALTER LIBRARYからALTER SESSION](#811-sql文-alter-libraryからalter-session)
  - [8.12. SQL文: ALTER SYNONYMからCOMMENT](#812-sql文-alter-synonymからcomment)
  - [8.13. SQL文: CREATE COMMITからCREATE JAVA](#813-sql文-create-commitからcreate-java)
  - [8.14. SQL文: CREATE LIBRARYからCREATE SCHEMA](#814-sql文-create-libraryからcreate-schema)
  - [8.15. SQL文: CREATE SEQUENCEからDROP CLUSTER](#815-sql文-create-sequenceからdrop-cluster)
  - [8.16. SQL文: DROP CONTEXTからDROP JAVA](#816-sql文-drop-contextからdrop-java)
  - [8.17. SQL文: DROP LIBRARYからDROP SYNONYM](#817-sql文-drop-libraryからdrop-synonym)
  - [8.18. SQL文: DROP TABLEからLOCK TABLE](#818-sql文-drop-tableからlock-table)
  - [8.19. SQL文: MERGEからUPDATE](#819-sql文-mergeからupdate)
  - [8.20. 構文図の読み方](#820-構文図の読み方)
  - [8.21. SQL操作時の自動ロックと手動ロックのメカニズム](#821-sql操作時の自動ロックと手動ロックのメカニズム)
  - [8.22. Oracleと標準SQL](#822-oracleと標準sql)
  - [8.23. Oracleの正規表現のサポート](#823-oracleの正規表現のサポート)
  - [8.24. Oracle SQLの予約語とキーワード](#824-oracle-sqlの予約語とキーワード)
  - [8.25. 詳細な例](#825-詳細な例)
- [9. SQL Server](#9-sql-server)
- [10. Teradata](#10-teradata)
  - [10.1. SQLデータ操作言語入門](#101-sqlデータ操作言語入門)
    - [10.1.1. 変更と追加](#1011-変更と追加)
  - [10.2. Select文](#102-select文)
    - [10.2.1. SELECT](#1021-select)
    - [10.2.2. SELECT AND CONSUME](#1022-select-and-consume)
    - [10.2.3. SELECT ... INTO](#1023-select--into)
    - [10.2.4. WITH DELETED ROWS](#1024-with-deleted-rows)
    - [10.2.5. AS JSON](#1025-as-json)
    - [10.2.6. Select List構文](#1026-select-list構文)
    - [10.2.7. WITH修飾子](#1027-with修飾子)
    - [10.2.8. FROM句](#1028-from句)
    - [10.2.9. WHERE句](#1029-where句)
    - [10.2.10. GROUP BY句](#10210-group-by句)
    - [10.2.11. HAVING句](#10211-having句)
    - [10.2.12. QUALIFY句](#10212-qualify句)
    - [10.2.13. SAMPLE句](#10213-sample句)
    - [10.2.14. EXPAND ON句](#10214-expand-on句)
    - [10.2.15. ORDER BY句](#10215-order-by句)
    - [10.2.16. WITH句](#10216-with句)
    - [10.2.17. 検索条件内のSUBQUERYの指定](#10217-検索条件内のsubqueryの指定)
    - [10.2.18. 相関subquery](#10218-相関subquery)
    - [10.2.19. スカラー サブクエリー](#10219-スカラー-サブクエリー)
  - [10.3. 外部データの操作](#103-外部データの操作)
    - [10.3.1. 外部テーブルのクエリー](#1031-外部テーブルのクエリー)
    - [10.3.2. 外部ファイルのクエリー](#1032-外部ファイルのクエリー)
    - [10.3.3. WRITE_NOS](#1033-write_nos)
  - [10.4. 集合演算子](#104-集合演算子)
    - [10.4.1. SQL集合演算子](#1041-sql集合演算子)
    - [10.4.2. 集合演算子のルール](#1042-集合演算子のルール)
    - [10.4.3. 集合演算子の優先順位](#1043-集合演算子の優先順位)
    - [10.4.4. ALLオプションの使用による重複行の保存](#1044-allオプションの使用による重複行の保存)
    - [10.4.5. 集合結果の属性](#1045-集合結果の属性)
    - [10.4.6. 派生テーブルでの集合演算子](#1046-派生テーブルでの集合演算子)
    - [10.4.7. SUBQUERYでの集合演算子](#1047-subqueryでの集合演算子)
    - [10.4.8. INSERT ... SELECT文での集合演算子](#1048-insert--select文での集合演算子)
    - [10.4.9. ビュー定義における集合演算子](#1049-ビュー定義における集合演算子)
    - [10.4.10. 集合演算子によって結合された問合わせ](#10410-集合演算子によって結合された問合わせ)
    - [10.4.11. INTERSECT演算子](#10411-intersect演算子)
    - [10.4.12. MINUS/EXCEPT演算子](#10412-minusexcept演算子)
    - [10.4.13. UNION演算子](#10413-union演算子)
  - [10.5. 結合式](#105-結合式)
    - [10.5.1. 結合](#1051-結合)
    - [10.5.2. 内部結合](#1052-内部結合)
    - [10.5.3. 通常の内部結合](#1053-通常の内部結合)
    - [10.5.4. 相互結合](#1054-相互結合)
    - [10.5.5. 自己結合](#1055-自己結合)
    - [10.5.6. 外部結合](#1056-外部結合)
    - [10.5.7. 外部結合の定義](#1057-外部結合の定義)
    - [10.5.8. 外部結合の関係代数](#1058-外部結合の関係代数)
    - [10.5.9. 左外部結合](#1059-左外部結合)
    - [10.5.10. 右外部結合](#10510-右外部結合)
    - [10.5.11. 完全外部結合](#10511-完全外部結合)
    - [10.5.12. 複数テーブルの結合](#10512-複数テーブルの結合)
    - [10.5.13. 外部結合で使用するON句のコーディング](#10513-外部結合で使用するon句のコーディング)
    - [10.5.14. 外部結合でのON句とWHERE句のコーディング](#10514-外部結合でのon句とwhere句のコーディング)
    - [10.5.15. 外部結合のケース スタディ](#10515-外部結合のケース-スタディ)
    - [10.5.16. ケース スタディの例](#10516-ケース-スタディの例)
    - [10.5.17. 適切な応答セットを判別するための手法](#10517-適切な応答セットを判別するための手法)
    - [10.5.18. 外部結合を使用するための指針](#10518-外部結合を使用するための指針)
    - [10.5.19. 構文規則](#10519-構文規則)
    - [10.5.20. 文の独立性のサポート](#10520-文の独立性のサポート)
    - [10.5.21. NULL](#10521-null)
    - [10.5.22. ABORT](#10522-abort)
    - [10.5.23. BEGIN TRANSACTION](#10523-begin-transaction)
    - [10.5.24. CALL](#10524-call)
    - [10.5.25. CHECKPOINT](#10525-checkpoint)
    - [10.5.26. COMMENT (コメント取得形式)](#10526-comment-コメント取得形式)
    - [10.5.27. COMMIT](#10527-commit)
    - [10.5.28. DELETE](#10528-delete)
    - [10.5.29. ECHO](#10529-echo)
    - [10.5.30. END TRANSACTION](#10530-end-transaction)
    - [10.5.31. EXECUTE (マクロ形式)](#10531-execute-マクロ形式)
    - [10.5.32. INSERT/INSERT ... SELECT](#10532-insertinsert--select)
    - [10.5.33. LOCKINGリクエスト修飾子](#10533-lockingリクエスト修飾子)
    - [10.5.34. MERGE](#10534-merge)
    - [10.5.35. ROLLBACK](#10535-rollback)
    - [10.5.36. UPDATE](#10536-update)
    - [10.5.37. UPDATE (Upsert形式)](#10537-update-upsert形式)
    - [10.5.38. USINGリクエスト修飾子](#10538-usingリクエスト修飾子)
    - [10.5.39. 問合わせおよびワークロード分析の文](#10539-問合わせおよびワークロード分析の文)
    - [10.5.40. COLLECT DEMOGRAPHICS](#10540-collect-demographics)
    - [10.5.41. COLLECT STATISTICS(QCD形式)](#10541-collect-statisticsqcd形式)
    - [10.5.42. DROP STATISTICS (QCD形式)](#10542-drop-statistics-qcd形式)
    - [10.5.43. DUMP EXPLAIN](#10543-dump-explain)
    - [10.5.44. EXPLAINリクエスト修飾子](#10544-explainリクエスト修飾子)
    - [10.5.45. INITIATE INDEX ANALYSIS](#10545-initiate-index-analysis)
    - [10.5.46. INITIATE PARTITION ANALYSIS](#10546-initiate-partition-analysis)
    - [10.5.47. INSERT EXPLAIN](#10547-insert-explain)
    - [10.5.48. RESTART INDEX ANALYSIS](#10548-restart-index-analysis)
  - [10.6. 表記規則](#106-表記規則)
    - [10.6.1. 構文の読み方](#1061-構文の読み方)
    - [10.6.2. このマニュアルで使用している文字簡略表記](#1062-このマニュアルで使用している文字簡略表記)
  - [10.7. パフォーマンスに関する考慮事項](#107-パフォーマンスに関する考慮事項)
    - [10.7.1. DML文の行数のログ](#1071-dml文の行数のログ)
    - [10.7.2. INSERT ...SELECTリクエストの最適化](#1072-insert-selectリクエストの最適化)
    - [10.7.3. バルクSQLエラー ロギング](#1073-バルクsqlエラー-ロギング)
    - [10.7.4. TOP n行](#1074-top-n行)
    - [10.7.5. 再帰的問合わせの使用](#1075-再帰的問合わせの使用)
    - [10.7.6. サンプリング方式](#1076-サンプリング方式)
    - [10.7.7. DISTINCTと複数DISTINCT集約](#1077-distinctと複数distinct集約)
    - [10.7.8. マージ結合とパフォーマンス](#1078-マージ結合とパフォーマンス)
  - [10.8. 追加情報](#108-追加情報)
    - [10.8.1. Teradataリンク](#1081-teradataリンク)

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
## 8.1. Oracle SQLの概要
## 8.2. Oracle SQLの基本要素
## 8.3. 疑似列
## 8.4. 演算子
## 8.5. 式
## 8.6. 条件
## 8.7. ファンクション
## 8.8. 共通のSQL DDL句
## 8.9. SQL問合せおよび副問合せ
## 8.10. SQL文: ADMINISTER KEY MANAGEMENTからALTER JAVA
## 8.11. SQL文: ALTER LIBRARYからALTER SESSION
## 8.12. SQL文: ALTER SYNONYMからCOMMENT
## 8.13. SQL文: CREATE COMMITからCREATE JAVA
## 8.14. SQL文: CREATE LIBRARYからCREATE SCHEMA
## 8.15. SQL文: CREATE SEQUENCEからDROP CLUSTER
## 8.16. SQL文: DROP CONTEXTからDROP JAVA
## 8.17. SQL文: DROP LIBRARYからDROP SYNONYM
## 8.18. SQL文: DROP TABLEからLOCK TABLE
## 8.19. SQL文: MERGEからUPDATE
## 8.20. 構文図の読み方
## 8.21. SQL操作時の自動ロックと手動ロックのメカニズム
## 8.22. Oracleと標準SQL
## 8.23. Oracleの正規表現のサポート
## 8.24. Oracle SQLの予約語とキーワード
## 8.25. 詳細な例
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
## 10.1. SQLデータ操作言語入門
### 10.1.1. 変更と追加
## 10.2. Select文
### 10.2.1. SELECT
### 10.2.2. SELECT AND CONSUME
### 10.2.3. SELECT ... INTO
### 10.2.4. WITH DELETED ROWS
### 10.2.5. AS JSON
### 10.2.6. Select List構文
### 10.2.7. WITH修飾子
### 10.2.8. FROM句
### 10.2.9. WHERE句
### 10.2.10. GROUP BY句
### 10.2.11. HAVING句
### 10.2.12. QUALIFY句
### 10.2.13. SAMPLE句
### 10.2.14. EXPAND ON句
### 10.2.15. ORDER BY句
### 10.2.16. WITH句
### 10.2.17. 検索条件内のSUBQUERYの指定
### 10.2.18. 相関subquery
### 10.2.19. スカラー サブクエリー
## 10.3. 外部データの操作
### 10.3.1. 外部テーブルのクエリー
### 10.3.2. 外部ファイルのクエリー
### 10.3.3. WRITE_NOS
## 10.4. 集合演算子
### 10.4.1. SQL集合演算子
### 10.4.2. 集合演算子のルール
### 10.4.3. 集合演算子の優先順位
### 10.4.4. ALLオプションの使用による重複行の保存
### 10.4.5. 集合結果の属性
### 10.4.6. 派生テーブルでの集合演算子
### 10.4.7. SUBQUERYでの集合演算子
### 10.4.8. INSERT ... SELECT文での集合演算子
### 10.4.9. ビュー定義における集合演算子
### 10.4.10. 集合演算子によって結合された問合わせ
### 10.4.11. INTERSECT演算子
### 10.4.12. MINUS/EXCEPT演算子
### 10.4.13. UNION演算子
## 10.5. 結合式
### 10.5.1. 結合
### 10.5.2. 内部結合
### 10.5.3. 通常の内部結合
### 10.5.4. 相互結合
### 10.5.5. 自己結合
### 10.5.6. 外部結合
### 10.5.7. 外部結合の定義
### 10.5.8. 外部結合の関係代数
### 10.5.9. 左外部結合
### 10.5.10. 右外部結合
### 10.5.11. 完全外部結合
### 10.5.12. 複数テーブルの結合
### 10.5.13. 外部結合で使用するON句のコーディング
### 10.5.14. 外部結合でのON句とWHERE句のコーディング
### 10.5.15. 外部結合のケース スタディ
### 10.5.16. ケース スタディの例
### 10.5.17. 適切な応答セットを判別するための手法
### 10.5.18. 外部結合を使用するための指針
### 10.5.19. 構文規則
### 10.5.20. 文の独立性のサポート
### 10.5.21. NULL
### 10.5.22. ABORT
### 10.5.23. BEGIN TRANSACTION
### 10.5.24. CALL
### 10.5.25. CHECKPOINT
### 10.5.26. COMMENT (コメント取得形式)
### 10.5.27. COMMIT
### 10.5.28. DELETE
### 10.5.29. ECHO
### 10.5.30. END TRANSACTION
### 10.5.31. EXECUTE (マクロ形式)
### 10.5.32. INSERT/INSERT ... SELECT
### 10.5.33. LOCKINGリクエスト修飾子
### 10.5.34. MERGE
### 10.5.35. ROLLBACK
### 10.5.36. UPDATE
### 10.5.37. UPDATE (Upsert形式)
### 10.5.38. USINGリクエスト修飾子
### 10.5.39. 問合わせおよびワークロード分析の文
### 10.5.40. COLLECT DEMOGRAPHICS
### 10.5.41. COLLECT STATISTICS(QCD形式)
### 10.5.42. DROP STATISTICS (QCD形式)
### 10.5.43. DUMP EXPLAIN
### 10.5.44. EXPLAINリクエスト修飾子
### 10.5.45. INITIATE INDEX ANALYSIS
### 10.5.46. INITIATE PARTITION ANALYSIS
### 10.5.47. INSERT EXPLAIN
### 10.5.48. RESTART INDEX ANALYSIS
## 10.6. 表記規則
### 10.6.1. 構文の読み方
### 10.6.2. このマニュアルで使用している文字簡略表記
## 10.7. パフォーマンスに関する考慮事項
### 10.7.1. DML文の行数のログ
### 10.7.2. INSERT ...SELECTリクエストの最適化
### 10.7.3. バルクSQLエラー ロギング
### 10.7.4. TOP n行
### 10.7.5. 再帰的問合わせの使用
### 10.7.6. サンプリング方式
### 10.7.7. DISTINCTと複数DISTINCT集約
### 10.7.8. マージ結合とパフォーマンス
## 10.8. 追加情報
### 10.8.1. Teradataリンク