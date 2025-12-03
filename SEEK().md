SEEK(eExpression [, nWorkArea | cAlias [, nIndex | cIndexName [, nSession]]])<br>


### Remarks
Searches an indexed table for the first match of a record whose index key matches the provided eExpression.<br><br>

### Parameters
**eExpression**<br>
Expression that holds the value to search for in the index.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check. 0 or negative number indicates current work area.<br>

**cAlias**<br>
Character expression indicating the alias of the table to check.<br>

**nIndex**<br>
Index number from the open index list. 0 or negative indicates current controlling index.<br>

**cIndexName**<br>
Index name from the open index list.<br>

**nSession**<br>
Session ID containing work area or alias.  0 or negative indicates current data session.<br><br>

 
### Example

	* Demonstrate SEEK()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	SET INDEX TO COUNTY_NAME
	
	* The following returns true and the record
	* pointer now points at the first YORK county
	* record in the table
	? SEEK("YORK")
	? RECNO(),state,county


### Return Value
Logical<br><br>

### Note
You can only SEEK() on a table that has an open index.<br>

eExpression must be the same type as the key expression in the searched index.<br>

If SET NEAR is ON then if SEEK() fails to find the correct record, the next closest value is selected, otherwise the record pointer is placed after the end of file.<br>

During the execution of the SEEK(), the data session and work area may change as needed, but will return to the original settings upon successful completion of the SEEK command.<br><br>


### See Also
[[EOF()]] Function<br>
[[FOUND()]] Function<br>
[[INDEXSEEK()]] Function<br>
[[LOCATE]] Command<br>
[[SEEK]] Command<br>
[[SET NEAR]] Command<br>
[[SET KEY]] Command<br>
