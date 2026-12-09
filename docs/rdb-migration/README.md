# rdb-migration

自製 CLI 已移除. 在 MySQL, PostgreSQL, SQLite 之間搬資料時, 依情境選下面的開源工具.

自製 CLI 做過的事 (任兩端互搬, 自動建表, 中斷續跑, 只搬資料進既有表) 沒有單一專案完整取代. 下表是對應方式.

## 怎麼選 (Chooser)

| 情境 | 工具 | 做得到 | 做不到 |
| :--- | :--- | :--- | :--- |
| MySQL, SQLite 或 MSSQL 單向進 PostgreSQL, 要一次做完型別對映, 建表, 匯入與重建索引 | [pgloader](https://github.com/dimitri/pgloader) | 單指令離線全量, 並針對 RDS 權限限制優化 | 持續增量 |
| PostgreSQL 之間同步或升級, 含跨 RDS, Cloud SQL, Supabase | [PeerDB](https://github.com/PeerDB-io/peerdb) | Go 原生讀 Logical Replication Slot, 高併發全量加 CDC, 附 Web UI | MySQL 來源 |
| MySQL, PostgreSQL, Oracle, SQL Server 的即時 CDC, 目標表已經建好 | [Debezium](https://github.com/debezium/debezium) 加 Debezium Server | 讀 Binlog / WAL, 可不經 Kafka 直接寫入目標 DB | 不會自動轉換來源 DDL |
| MySQL 與 PostgreSQL, Oracle, SQL Server, MongoDB 之間的批次遷移 | [ReplicaDB](https://github.com/osalvador/ReplicaDB) | Java 多執行緒讀取, 呼叫目標原生高速載入 (例如 Postgres `COPY`), 全量或 Watermark 增量 | 毫秒級連續 Binlog/WAL CDC; 要先建好目標 Schema |
| MySQL 與 MySQL 之間遷移或雙向同步, 含不同版本或不同雲端 RDS | [dtle](https://github.com/actiontech/dtle) | Go, 全量加增量, 無主鍵表, Data Check, GTID 斷點續傳 | PostgreSQL |
| 數十種資料庫, 資料量大, 或遷移中要做欄位清洗 | [SeaTunnel](https://github.com/apache/seatunnel) | 分散式, 全量加 CDC, 多表合併, 設定檔驅動的 Transform | 小遷移會覺得架構過重 |

## 舊指令對到哪裡

| 以前 `rdb-migration` 在做的事 | 現在用 |
| :--- | :--- |
| MySQL 或 SQLite 整庫搬進 PostgreSQL, 並自動建表 | pgloader |
| 應用程式已建好目標表, 只搬資料 (以前的 `--data-only`) | 批次用 ReplicaDB; 要持續跟上來源用 Debezium Server |
| MySQL 搬到另一個 MySQL, 中斷後續跑 | dtle (GTID) |
| PostgreSQL 搬到另一個 PostgreSQL, 並持續同步 | PeerDB |
| 搬的過程要改欄位 | SeaTunnel |
| PostgreSQL 或 MySQL 寫進 SQLite | 本清單沒有對應工具 |
| PostgreSQL 自動建表再搬進 MySQL | 本清單沒有對應工具. pgloader 只進 PostgreSQL; ReplicaDB 與 Debezium 要目標 Schema 先存在 |

名詞見 [terminology.md](terminology.md).
