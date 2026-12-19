CREATE CURSOR cFile from ARRAY ArrayName<br>

CREATE CURSOR cFile <br>
&nbsp;&nbsp;&nbsp;&nbsp;(cField cType [(nWidth [,nPrecision])] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField cType [(nWidth [,nPrecision])]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField...]) <br>

_**Slated for Version 2.0**_
CREATE CURSOR cFile <br>
&nbsp;&nbsp;&nbsp;&nbsp;(cField cType [(nWidth [,nPrecision])] [NULL | NOTNULL] [ENCRYPTED] [NOCPTRANS]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[AUTOINC [NEXTVALUE nNext [STEP nStep]]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField cType [(nWidth [,nPrecision])] [NULL | NOTNULL] [ENCRYPTED] [NOCPTRANS]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField...]) [CODEPAGE nCodePage] [COLLATE cCollateSequence] [ENCRYPTED]<br>


### Remarks
Create a JAXBase DBF table.<br>

### Abbreviation
CREA CURS<br>

### Parameters
**cFile**<br>
Character literal name of the cursor to create.<br>

**cField**<br>
Character literal name of a field in the cursor.<br>

**cType**<br>
Character literal type code.  See [[AFIELDS()]] Function.

**nWidth**<br>
Numeric literal for width of the field.<br>

**nPrecision**
Numeric literal for number of places to the right of the decimal point are supported (for numeric non Integer fields).<br>

**NULL | NOT NULL** (Version 2.0)<br>
Indicates if the field can hold a null value.<br>


**ENCRYPTED** (Version 2.0)<br>
Indicates that encryption should be used when writing to the table.  (Version 2.0)

**NOCPTRANS** (Version 2.0)<br>
Indicates that the field should not allow Code Page translation.  (Version 2.0)

**AUTOINC [NEXTVALUE nNext [STEP nStep]]** (Version 2.0)<br>
The field is autoincrementing and by default has a nNext value of 1 and nStep value of 1 if nNext or nStep are omitted.  AUTOINC values are integer only and can range from -2,147,483,647 to 2,147,483,647.<br>
**Note:** MySQL automatically sets autoinc step value to the default global value (typically 1) and can only be changed via a direct SQL command affecting the all MySQL databases.<br>

**CODEPAGE nCodePage** (Version 2.0)<br>
Specifies the code page to use for this cursor.  See [[Code Page Support]]<br>

**COLLATE cCollateSequence** (Version 2.0)<br>
Specifies the collation sequence other than the default of MACHINE. <br>
See [[Supporting International Applications]]

**FROM ARRAY ArrayName**<br>
Array name holding field information.  See [[AFIELDS()]] Function


### Example

	* Demonstrate CREATE TABLE
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	CREATE TABLE TEST1 (Name C(20), Age I)
	DISPLAY STRUCTURE
	
	* Once the table is closed, it is deleted
	USE
	

 
### Note
A cursor is a transient table and is removed from the drive when closed or the program terminates normally.<br>

By default, cursors are created in the Work Folder (typically C:\ProgramData\JAX\Work).  Cursors are always created and opened exclusively.<br>

You cannot open a cursor with the USE command.<br>

The new cursor will be opened in the lowest available work area.<br>

nStep cannot be a value under one.<br>

A cursor can hold up to 254 fields in Version 1 and 1023 fields in Version 2.<br>

You can create a copy of a cursor to a table or file using the COPY command.  Copying to a DBF will transfer all structural elements to the target DBF.

### See Also
[[AFIELDS()]] Function<br>
[[CREATE TABLE]] Command<br>
[[DISPLAY STRUCTURE]] Command<br>
[[USE]]<br>
[[TABLEHEADER]]<br>
[[Code Page Support]]<br>
[[Supporting International Applications]]<br>
