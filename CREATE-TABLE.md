CREATE TABLE cFile from ARRAY ArrayName [AS JAX | VFP | FOX26]<br>

CREATE TABLE cFile <br>
&nbsp;&nbsp;&nbsp;&nbsp;(cField cType [(nWidth [,nPrecision])] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField cType [(nWidth [,nPrecision])]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField...]) <br>
&nbsp;&nbsp;&nbsp;&nbsp;[AS JAX | FOX26 | VFP9 | DBASE]<br>

_**Slated for Version 2.0**_<br>
CREATE TABLE cFile <br>
&nbsp;&nbsp;&nbsp;&nbsp;(cField cType [(nWidth [,nPrecision])] [NULL | NOTNULL] [ENCRYPTED] [NOCPTRANS]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[AUTOINC [NEXTVALUE nNext [STEP nStep]]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField cType [(nWidth [,nPrecision])] [NULL | NOTNULL] [ENCRYPTED] [NOCPTRANS]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, cField...]) [CODEPAGE nCodePage] [COLLATE cCollateSequence] [ENCRYPTED]<br>


### Remarks
Create a JAXBase DBF table.<br>

### Abbreviation
CREA TABL<br>

### Parameters
**cFile**<br>
Character literal name of the table to create.<br>

**cField**<br>
Character literal name of a field in the table.<br>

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
**Note:** MySQL automatically sets autoinc steo vakye to the default global value (typically 1) and can only be changed via a direct SQL command to the MySQL database.<br>

**CODEPAGE nCodePage** (Version 2.0)<br>
Specifies the code page to use for this table.  See [[Code Page Support]]<br>

**COLLATE cCollateSequence** (Version 2.0)<br>
Specifies the collation sequence other than the default of MACHINE. <br>
See [[Supporting International Applications]]

**FROM ARRAY ArrayName**<br>
Array name holding field information.  See [[AFIELDS()]] Function

**AS JAX | FOX26 | VFP9** – FOX26 and VFP9 Slated for Version 0.8<br>
By default, all DBF files are created as JAX (JAXBase) tables and cannot be directly opened by other legacy dialects.  AS provides a way to create a table that can be opened by the respective dialects.<br>


### Example

	* Demonstrate CREATE TABLE
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	CREATE TABLE TEST1 (Name C(20), Age I)
	DISPLAY STRUCTURE
	USE
	
	* Show that it's still there
	DIR TEST1

 
### Note
If a path is not specified in cFile then the table is placed in the default path.<br>

The new table will be opened in the lowest available work area.<br>

nStep cannot be a value under one.  **Note:** The nStep value is ignored and defaults to 1 by the MySQL database engine.<br>

A table can hold up to 254 fields in Version 1 and 1024 fields in Version 2.<br>

Use FOX26 if you are trying to create a table for FoxPro 2.6 or earlier and VFP if you are trying to create a table that can be read by Visual FoxPro.<br>

JAXBase does not convert legacy DBF files, rather it reads and writes to the best of its ability.  You should back up legacy tables before using them in JAXBase or open them with NOUPDATE.<br>

If you want to convert a legacy table, open it up and use the COPY command to create a JAXBase table.

### See Also
[[AFIELDS()]] Function<br>
[[COPY TO]] Command<br>
[[DISPLAY STRUCTURE]] Command<br>
[[USE]]<br>
[[TABLEHEADER]]<br>
[[Code Page Support]]<br>
[[Supporting International Applications]]<br>
