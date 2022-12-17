`INSERT          dbo.atac_configurations`
		`(`
		        `table_name,`
			`column_name,`
			`datatype_name,`
                        `scale`
		`)`
`SELECT          CONCAT(sch.name COLLATE DATABASE_DEFAULT, '.', tbl.name COLLATE DATABASE_DEFAULT) AS table_name,`
		`col.name AS column_name,`
		`'datetime2' AS datatype_name,`
                `'3' AS scale`
`FROM            sys.columns AS col`
`INNER JOIN      sys.types AS typ ON typ.user_type_id = col.user_type_id`
		        `AND typ.name = 'datetime'`
`INNER JOIN      sys.tables AS tbl ON tbl.object_id = col.object_id`
`INNER JOIN      sys.schemas AS sch ON sch.schema_id = tbl.schema_id;`