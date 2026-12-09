# rdb-migration — 術語表 (Terminology)

本表只定義選工具時會碰到的詞. 各工具的操作以該專案文件為準.

| 中文 | English | 定義 |
| :--- | :--- | :--- |
| 全量 | Full load / snapshot | 把來源目前的資料整批抄到目標, 不依賴之後的變更流 |
| 增量 | Incremental | 只搬上次之後變更的列 |
| CDC | Change Data Capture | 持續讀取來源的變更流, 近即時寫到目標 |
| Binlog | Binary log | MySQL 的變更日誌. Debezium 與 dtle 讀它做增量 |
| WAL | Write-Ahead Log | PostgreSQL 的預寫日誌. Logical Replication 從這裡取出列變更 |
| Logical Replication Slot | Logical replication slot | PostgreSQL 保留尚未被消費者讀走的邏輯變更. PeerDB 直接解析它 |
| Watermark | Watermark | 批次增量的水位, 通常是單調遞增的時間或整數鍵. ReplicaDB 用它決定下一批從哪裡讀, 不是連續的 Binlog/WAL |
| GTID | Global Transaction Identifier | MySQL 交易的全域編號. dtle 用它從斷點續傳 |
| Data Check | Data check | 搬完後比對來源與目標的資料是否一致. dtle 提供 |
| Schema | Schema | 表, 欄位, 索引與約束. pgloader 會在目標 PostgreSQL 自動建立; Debezium 與 ReplicaDB 要求目標端先建好 |
| Transform | Transform | 遷移途中改欄位或合併多表. SeaTunnel 以設定檔做這件事 |
