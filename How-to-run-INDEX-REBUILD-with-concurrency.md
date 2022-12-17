`INSERT          dbo.atac_queue`
                `(`
                        `statement_id,`
                        `action_code,`
                        `status_code,`
                        `sort_order,`
                        `phase,`
                        `entity,`
                        `sql_text,`
                        `log_text`
                `)`
`SELECT          ROW_NUMBER() OVER (ORDER BY ps.used_page_count DESC, tbl.name, ind.name) AS statement_id,`
                `'tsql' AS action_code,`
                `'L' AS status_code,`
                `210 AS sort_order,`
                `CONCAT(QUOTENAME(sch.name COLLATE DATABASE_DEFAULT), '.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT)) AS entity,`
                `5 AS phase,`
                `CASE`
                        `WHEN ds.type = 'PS' THEN CONCAT('ALTER INDEX ', QUOTENAME(ind.name COLLATE DATABASE_DEFAULT), ' ON ', QUOTENAME(sch.name COLLATE DATABASE_DEFAULT), '.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT), ' REBUILD PARTITION = ', ps.partition_number, ';')`
                        `ELSE CONCAT('ALTER INDEX ', QUOTENAME(ind.name COLLATE DATABASE_DEFAULT), ' ON ', QUOTENAME(sch.name COLLATE DATABASE_DEFAULT), '.', QUOTENAME(tbl.name COLLATE DATABASE_DEFAULT), ' REBUILD;')`
                `END AS sql_text,`
                `CONCAT(ps.used_page_count, ' pages') AS log_text`
`FROM            sys.tables AS tbl`
`INNER JOIN      sys.schemas AS sch ON sch.schema_id = tbl.schema_id`
`INNER JOIN      sys.indexes AS ind ON ind.object_id = tbl.object_id`
                        `AND ind.type >= 1`
`INNER JOIN      sys.data_spaces AS ds ON ds.data_space_id = ind.data_space_id`
`INNER JOIN      sys.dm_db_partition_stats AS ps ON ps.object_id = ind.object_id`
                        `AND ps.index_id = ind.index_id;`

`WITH cte_ready(status_code)`
`AS (`
        `SELECT TOP(1)   aqe.status_code`
        `FROM            dbo.atac_queue AS aqe`
        `ORDER BY        aqe.statement_id`
`)`
`UPDATE  cte`
`SET     cte.status_code = 'R'`
`FROM    cte_ready AS cte;`

`EXEC dbo.usp_atac_process;`

`-- Now start as many other instances of usp_atac_process as you see fit.`
`-- My test database takes 8 hours to run in serial and 20 minutes with multiple instances for usp_atac_process;`

`-- Statistics`
`SELECT          aqe.session_id,`
                `COUNT(*) AS statement_count,`
                `DATEADD(MILLISECOND, SUM(DATEDIFF(MILLISECOND, aqe.statement_start, aqe.statement_end)), CAST('00:00:00.000' AS TIME(3))) AS time_working,`
                `DATEADD(MILLISECOND, DATEDIFF(MILLISECOND, MIN(aqe.statement_start), MAX(aqe.statement_end)), CAST('00:00:00.000' AS TIME(3))) AS time_spent`
`FROM            dbo.atac_queue AS aqe`
`GROUP BY        aqe.session_id`
`ORDER BY        aqe.session_id;`