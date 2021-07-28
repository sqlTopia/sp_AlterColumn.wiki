This procedure aims to alter the data type and/or metadata for one or more columns. 
Things can get complicated when dependent objects are referencing the column you want to change, such as foreign keys, calculated columns, and more.
All these concerns are addressed with this procedure.

Let us have a look at the atac_configuration table and its columns

* schema_name - The schema name for the table containing the column you want to change
* table_name - The table name containing the column you want to change
* column_name - The name of the column you want to change
* tag - Enables multiple sets of changes
* new_column_name - Type new name here if you want to change the column name
* datatype_name - The data type name for the column you want to change
* max_length - The maximum length for the column you want to change
* precision - The precision for the column you want to change
* scale - The scale for the column you want to change
* collation_name - The new collation name for the column you want to change. Use NULL to keep the existing collation or use empty space for deleting the current collation and inherit the database collation default.
* is_nullable - Type "yes" to make it nullable, "no" to make it non-nullable, or NULL to keep as is.
* xml_collection_name - The new XML collection name for the column you want to change. Use NULL to keep the existing collection or use empty space to remove the collection name.
* datatype_default_name - The new data type default name for the column you want to change. Use NULL to keep the existing default or use empty space for deleting the current default.
* datatype_rule_name - The new data type rule name for the column you want to change. Use NULL to keep the existing default or use empty space for deleting the current rule.

When you have added the new information for the column, just call procedure sp_AlterColumn.
It will automatically add referenced columns using existing foreign keys and change the metadata for these columns as well.

All logging will be made to table atac_queue, where you will also see the changes' current progress.
If you think the process is taking too long time to finish, just call as many instances of procedure atac_process as you see fit. They will communicate internally and divide the tasks defined in the atac_queue table between them without interrupting each other (does not create deadlocks using same objects).