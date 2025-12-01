CURREC(nRecNo [, lRecStatus] [, nWorkAreak | cAlias])<br>


### Remarks
Returns a record object directly from the current record in a JAXBase table.<br><br>

### Parameters
**nRecNo**<br>
Numeric expression of the record to fetch.  A record number of 0 indicates the current record.<br>

**lRecStatus**<br>
If set to a value of true (.T.), returns the following properties in the Record Object.<br>

Name | Data   Type | Description
-- | -- | --
_CURIDX | Integer | Value of the index in control. Use NDX() to get the   name.
_DELETED | Logical | A value of true (.T.) indicates the record is marked   for deletion
_RECNO | Integer | Absolute record number

**nWorkArea**<br>
Numeric expression that indicates which work area to use.<br>

**cAlias**<br>
Character expression that indicates which alias to use.<br><br>

### Example
>`* Demonstrate CURVAL()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\counties")`<br>
>`GOTO TOP`<br>
>
>`SCATTER NAME oRec1		&& Fetch the values of record 1`<br>
>`oRec2=CURVAL(100,.T.)	&& Fetch the values of record 100`<br>
>`DISP MEMO LIKE orec*	&& Display the two records`<br>

<br>

### Return Value
JAXBase Record Object<br><br>

