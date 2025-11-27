SKIP [nExpr | TOP | BOTTOM] [IN nWorkArea | cAlias [SESSION nSessionID]]<br>

### Remarks
Advances the record pointer.  <br><br>

### Parameters
**nExpr**<br>
Numeric expression that indicates how many records to move down towards the bottom of the table if the value is positive, and how many records to move up towards the top of the table if the value is negative.<br>

**TOP**<br>
Set the record pointer to the logical top of the file.  An active index may change the order of the table, and the logical top is the first record pointed to by the index.<br>

**BOTTOM**<br>
Set the record pointer to the logical bottom of the file.  An active index may change the order of the table, and the logical bottom is the last record pointed to by the index.<br>

**IN nWorkArea | cAlias**<br>
Advances the record pointer in the indicated  work area or alias.  0 is the current work area.<br>

**SESSION nSessionID**<br>
Indicates which session the work area or alias is in.  0 indicates the current session.<br>


### Example
>`* Demonstrate SKIP command`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`? RECNO()`<br>
>`SKIP 3`<br>
>`? RECNO()`<br>


 
### Note
If SKIP is issued with no expression, the default is to move the record pointer one row down.  If the SKIP command has a positive numeric expression, then the record pointer is moved down that many records.  If negative, the record pointer moves up toward the beginning of the file that many records.<br>

An expression, TOP, or BOTTOM must be included if the IN clause is included.<br>

If the record pointer tries to go past the beginning of the table order, then BOF() will return True (.T.) and if it attempts to go past the end of the table order, EOF() will return True (.T.).  If skip is issued with a positive value after the record pointer has reached the end of the table and EOF() is set to true, then an error is generated.  The same is true for attempting to skip with a negative value when the pointer is already at the top of the file and BOF() is set to true.<br>

### See Also
[[GOTO]] Command<br>
[[USE]] Command<br>
