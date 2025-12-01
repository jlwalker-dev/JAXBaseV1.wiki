DELETED([nWorkArea | cAlias])<br>


### Remarks<br>
Returns whether the current record is deleted.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**
Character expression indicating the alias of the table to check.<br><br>

### Example
>`* Demonstrate DELETED()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\counties")`<br>
>`GOTO TOP`<br>
>`DELETE`<br>
>`? DELETED()	&& Returns .T.`<br>
>`RECALL`<br>
>`? DELETED()	&& Returns .F.`<br>


### Return Value
Logical<br>

### Note
Only local tables and cursors from tables or SQL tables can be queried with DELETED().<br>

DELETED() returns a value of True (.T.) if the current record is marked for deletion.<br><br>

### See Also
[[DELETE]] Command<br>
[[PACK]] Command<br>
[[RECALL]] Command<br>
[[SET DELETED]] Command<br>
