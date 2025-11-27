PACK [MEMO | DBF] [IN nWorkarea | cAlias]<br>


### Remarks
Removes all records from a DBF file that are marked for deletion.<br><br>

### Parameters
**MEMO | DBF**<br>
MEMO only packs the memo file while DBF causes the DBF and MEMO files to be packed and any open indexes to be reindexed.<br>

**IN nWorkArea | cAlias**<br>
The PACK command will be run against the table in nWorkArea or with the alias name of cAlias<br><br>

### Example
>`* Demonstrate`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE Test1 (NAME c(20))`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JOHN SMITH")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JANE SMITH")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JOHN DOE")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JANE DOE")`<br>
>`? RECCOUNT(),"records found"`<br>
>
>`GOTO 2`<br>
>`DELETE REST`<br>
>`PACK`<br>
>`? RECCOUNT(),"records found"`<br>


### Note
PACK will not work against a table or cursor that is set as NOUPDATE.<br>

If the MEMO keyword is used against a table that has no Memo file, the command is ignored.<br>

If there is no open table in nWorkArea or the cAlias name is not found, an error is generated.<br>

If work area or alias is omitted, the current work area is used.<br><br>

### See Also
[[DELETE]] Command<br>
[[RECALL]] Command<br>
[[REINDEX]] Command<br>
[[SET DELETED]] Command<br>
