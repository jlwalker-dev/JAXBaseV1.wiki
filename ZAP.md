ZAP [TABLE [database!]tableName] [IN nWorkArea | cAlias [SESSION nSessionID]]<br>

### Remarks
Removes all records from a table and causes all open indexes to be reindexed.<br><br>

### Parameters
**TABLE [dababase!]tableName**<br>
Specifieds which table in the specified or currently active SQL database to truncate, or the physical DBF table to zap.<br>

**IN nWorkArea | cAlias**<br>
Indicates which work area or alias to use.  0 is the current work area.<br>

**Session nSessionID**<br>
Indicates in which session the work area or alias is located.<br><br>

### Note
When using **IN [database!table]**, it is best to include the database name to make JAXBase aware that you wish to only truncate a SQL table.  If the database is not included, JAXBase will first look in the currently selected, active database.  If there is no matching table, it will attempt to find an open alias with that name.

ZAP is the same thing as DELETE ALL followed by PACK, but ZAP is faster.<br>

A DBF table must be used in EXCLUSIVE mode to ZAP, otherwise an error is generated.<br>

You cannot ZAP a cursor that is READONLY.<br>

Any open or registered indexes will be recreated.<br><br>


### See Also
[[DELETE]] Command<br>
[[PACK]] Command<br>
[[TRUNCATE]] Command<br>
