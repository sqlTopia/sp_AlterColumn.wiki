```
SET NOCOUNT ON;

TRUNCATE TABLE  dbo.atac_queue;

INSERT          dbo.atac_queue
                (
                        statement_id,
                        action_code,
                        status_code,
                        sort_order,
                        entity,
                        phase,
                        sql_text,
                        log_text
                )
SELECT          ROW_NUMBER() OVER (ORDER BY ps.used_page_count DESC, tbl.name, ind.name) AS statement_id,
                N'sffx' AS action_code,
                N'L' AS status_code,
                110 AS sort_order,
                CONCAT(QUOTENAME(SCHEMA_NAME(tbl.schema_id)), N'.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT)) AS entity,
                3 AS phase,
                CASE
                        WHEN ds.type = 'PS' THEN CONCAT(N'ALTER INDEX ', QUOTENAME(ind.name COLLATE DATABASE_DEFAULT), N' ON ', QUOTENAME(SCHEMA_NAME(tbl.schema_id)), N'.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT), N' REBUILD PARTITION = ', ps.partition_number, N' WITH (MAXDOP = 1);')
                        ELSE CONCAT(N'ALTER INDEX ', QUOTENAME(ind.name COLLATE DATABASE_DEFAULT), N' ON ', QUOTENAME(SCHEMA_NAME(tbl.schema_id)), N'.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT), N' REBUILD WITH (MAXDOP = 1);')
                END AS sql_text,
                CONCAT(ps.used_page_count, N' pages') AS log_text
FROM            sys.tables AS tbl
INNER JOIN      sys.indexes AS ind ON ind.object_id = tbl.object_id
                        AND ind.type >= 1
INNER JOIN      sys.data_spaces AS ds ON ds.data_space_id = ind.data_space_id
INNER JOIN      sys.dm_db_partition_stats AS ps ON ps.object_id = ind.object_id
                        AND ps.index_id = ind.index_id;

WITH cteReady(status_code, rnk)
AS (
        SELECT  status_code, 
                ROW_NUMBER() OVER (PARTITION BY entity ORDER BY statement_id) AS rn
        FROM    dbo.atac_queue
)
UPDATE  cteReady
SET     status_code = N'R'
WHERE   rnk = 1;

EXEC dbo.atac_process;

-- Now start as many other instances of atac_process as you see fit.
-- My test database takes 8 hours to run in serial and 20 minutes with multiple instances for atac_process;

-- Statistics
SELECT          session_id,
                COUNT(*) AS statement_count,
                DATEADD(MILLISECOND, SUM(DATEDIFF(MILLISECOND, statement_start, statement_end)), CAST('00:00:00.000' AS TIME(3))) AS time_working,
                DATEADD(MILLISECOND, DATEDIFF(MILLISECOND, MIN(statement_start), MAX(statement_end)), CAST('00:00:00.000' AS TIME(3))) AS time_spent
FROM            dbo.atac_queue
GROUP BY        session_id
ORDER BY        session_id;
```