`
EXEC    dbo.sp_AlterColumn      @database_collation_name = 'Finnish_Swedish_100_CI_AS_SC_UTF8',
                                 @use_sql_agent = 1,
                                 @number_of_processes = 8,
                                 @verbose = 0;
`