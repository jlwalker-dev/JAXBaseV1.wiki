RENAME TABLE cTableSource TO cTableDestination


Status
Slated for Version 1.0
Remarks
Renames and/or moves a table and memo field file.

Parameters
cTableSource
Character literal specifying the name of the table.

cTableDestination
Character literal specifying the new name of the table.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

CREATE TEST1 (Name C(20), Info M)
USE

RENAME TEST1 TO TEST1_NEW
USE TEST1_NEW


Note
If the destination table name exists, an error is generated.

If the destination table name has a path that is different from the source table, the name is moved to the new path.

If a memo file for the table exists, will also be renamed and/or moved.

