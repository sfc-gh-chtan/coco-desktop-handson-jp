## 目的

`SNOWRETAIL_DB.SNOWRETAIL_SCHEMA.MART_SALES` を Dynamic Table として作成する。EC と店舗の販売明細を1つにまとめ、商品名の表記ゆれ（EC 478 種類 / 店舗 504 種類）を PRODUCT_MASTER の正式名称で解消する。

## 確認済みの前提（読み取り調査の結果）

- MART_SALES はまだ存在しない
- 実行環境: ロール ACCOUNTADMIN、ウェアハウス COMPUTE_WH、データベース SNOWRETAIL_DB
- 元テーブル（EC_DATA 550行、RETAIL_DATA 550行、PRODUCT_MASTER 125行）は、**すべて change_tracking = OFF**
- 販売の商品IDはすべて PRODUCT_MASTER に存在し、孤立はない
- 取引IDは EC（E始まり）と店舗（R始まり）を合わせた1,100件で重複なし
- 販売テーブルの単価はマスタの単価と全件一致している

## 決定事項（ユーザー回答）

| 項目 | 決定 |
| --- | --- |
| 粒度 | 取引明細（1取引1行） |
| 商品名 | PRODUCT_MASTER の正式名称で置換。元の名称は持たない |
| TARGET_LAG | 1 day |
| 作成先 | SNOWRETAIL_DB.SNOWRETAIL_SCHEMA、ウェアハウスは COMPUTE_WH |

## 設計

### 列構成

| 列 | 内容 |
| --- | --- |
| CHANNEL | 'EC' または 'STORE' |
| TRANSACTION_ID | 取引ID |
| TRANSACTION_DATE | 取引日 |
| PRODUCT_ID | 商品ID |
| PRODUCT_NAME | PRODUCT_MASTER の正式名称 |
| QUANTITY | 数量 |
| UNIT_PRICE | 販売テーブルの単価 |
| TOTAL_PRICE | 合計金額（販売テーブルの値） |

### 定義（案）

```sql
CREATE OR ALTER DYNAMIC TABLE SNOWRETAIL_DB.SNOWRETAIL_SCHEMA.MART_SALES
  TARGET_LAG = '1 day'
  WAREHOUSE = COMPUTE_WH
  REFRESH_MODE = AUTO
  INITIALIZE = ON_CREATE
  COMMENT = 'EC と店舗の販売明細を統合し、商品名を PRODUCT_MASTER の正式名称に統一したマート'
  AS
  SELECT s.CHANNEL, s.TRANSACTION_ID, s.TRANSACTION_DATE, s.PRODUCT_ID,
         m.PRODUCT_NAME, s.QUANTITY, s.UNIT_PRICE, s.TOTAL_PRICE
  FROM (
    SELECT 'EC' AS CHANNEL, TRANSACTION_ID, TRANSACTION_DATE, PRODUCT_ID, QUANTITY, UNIT_PRICE, TOTAL_PRICE
    FROM SNOWRETAIL_DB.SNOWRETAIL_SCHEMA.EC_DATA
    UNION ALL
    SELECT 'STORE', TRANSACTION_ID, TRANSACTION_DATE, PRODUCT_ID, QUANTITY, UNIT_PRICE, TOTAL_PRICE
    FROM SNOWRETAIL_DB.SNOWRETAIL_SCHEMA.RETAIL_DATA
  ) s
  JOIN SNOWRETAIL_DB.SNOWRETAIL_SCHEMA.PRODUCT_MASTER m
    ON s.PRODUCT_ID = m.PRODUCT_ID;
```

### 設計上の判断

- **INNER JOIN にする理由:** 販売の商品IDはすべてマスタにあり、孤立は0件であることを確認済み。マスタにない商品が将来入った場合は、その行がマートから消える。気になる場合は LEFT JOIN + COALESCE に変更できる。
- **REFRESH_MODE = AUTO にする理由:** 初回は Snowflake に判断させ、解決されたモード（INCREMENTAL / FULL）を確認する。本番用に固定するかは作成後に判断する。
- **CREATE OR ALTER を使う理由:** 冪等で、再実行しても安全。
- **SELECT * を使わない理由:** 元テーブルの列追加で壊れるのを防ぐ。
- **データ量が小さいため:** 1日ラグでも、リフレッシュのコストはほぼ無視できる。

## 実行手順（承認後）

1. **変更追跡を有効化（元テーブルの設定変更）:** EC_DATA、RETAIL_DATA、PRODUCT_MASTER に `ALTER TABLE ... SET CHANGE_TRACKING = TRUE`。データは変わらない。
2. **コンパイル検証:** SELECT 部分と CREATE 文を `only_compile` で検証。
3. **MART_SALES を作成:** 上記の CREATE 文を実行。ON_CREATE なので、その場でデータが入る。
4. **検証:** 下記のチェックを実行し、リフレッシュ状態を `SHOW DYNAMIC TABLES` と `DYNAMIC_TABLE_REFRESH_HISTORY` で確認。
5. **setup.sql への追記（任意）:** 再現性のため DDL を追記するか、ユーザーに確認する。

## 検証項目

- 行数が 1,100 件（EC 550 + 店舗 550）
- 売上合計が、EC_DATA と RETAIL_DATA の TOTAL_PRICE 合計の和と一致
- PRODUCT_NAME の種類数が 121 前後（商品IDと同数）に減っている
- TOTAL_PRICE = QUANTITY × UNIT_PRICE が全件成立
- 取引IDの重複なし
- scheduling_state = ACTIVE、リフレッシュモードの確認

## リスクと注意点

- **元テーブルへの変更:** 変更追跡の有効化は元テーブルの設定変更だが、データには影響しない。ACCOUNTADMIN ロールで実行するため権限は足りる。
- **商品名の情報損失:** 元の表記（`【期間限定】` など）は MART_SALES に残らない。セール区分が必要になった場合は、別途 PROMOTION 列を追加する必要がある。
- **TARGET_LAG = 1 day:** 元データが更新されても、MART_SALES の反映は最大1日遅れる。確認用に即時反映したいときは `ALTER DYNAMIC TABLE ... REFRESH` を手動で実行する。
- **既存の setup.sql は変更しない:** 追記は手順5でユーザーの承認を得てから行う。