SET DELETED ON | OFF [IN nWorkArea | cAlias]<br>


### Remarks
Tells JAXBase whether it should ignore records mark for deletion.<br><br>


### Parameters
**ON**<br>
Deleted records are ignored.<br>

**OFF**<br>
Deleted records are not ignored.<br>

**IN nWorkArea | cAlias** – Slated for Version 2.0<br><br>


### Note
The default is OFF.  When set ON, all records marked for deletion in tables or cursors are ignored when using any command except the following explicit commands:<br>

If the IN clause is included, the DETELTED settings are changed just for that work area or alias while the current table or cursor is in use.  If a SET DELETED is issued without the IN after that point, then the specific work area | alias settings are overwritten.<br><br>



[[GOTO]] Command<br>
[[INDEX]] Command<br>
[[INDEXSEEK()]] Function<br>
[[RECALL]] Command<br>
[[SEEK]] Command<br>
[[SEEK()]] Function<br>



