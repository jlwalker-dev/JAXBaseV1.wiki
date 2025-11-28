RENAME TABLE cTableSource TO cTableDestination<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Renames and/or moves a table and memo field file.<br><br>

### Parameters
**cTableSource**<br>
Character literal specifying the name of the table.<br>

**cTableDestination**<br>
Character literal specifying the new name of the table.<br><br>

### Example
>`* Demonstrate RENAME TABLE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TEST1 (Name C(20), Info M)`<br>
>`USE`<br>
>
>`RENAME TEST1 TO TEST1_NEW`<br>
>`USE TEST1_NEW`<br>


### Note
If the destination table name exists, an error is generated.<br>

If the destination table name has a path that is different from the source table, the name is moved to the new path.<br>

If a memo file for the table exists, will also be renamed and/or moved.<br>

