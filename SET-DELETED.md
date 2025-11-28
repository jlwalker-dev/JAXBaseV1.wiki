SET DELETED ON | OFF [IN nWorkArea | cAlias]


Remarks
Tells JAXBase whether it should ignore records mark for deletion.


Parameters
ON
Deleted records are ignored.

OFF
Deleted records are not ignored.

IN nWorkArea | cAlias – Slated for Version 2.0


Note
The default is OFF.  When set ON, all records marked for deletion in tables or cursors are ignored when using any command except the following explicit commands:

GOTO nRecord Command
INDEX Command
RECALL Command
SEEK Command
INDEXSEEK() Function
SEEK() Function

If the IN clause is included, the DETELTED settings are changed just for that work area or alias while the current table or cursor is in use.  If a SET DELETED is issued without the IN after that point, then the specific workarea | alias settings are overwritten.


