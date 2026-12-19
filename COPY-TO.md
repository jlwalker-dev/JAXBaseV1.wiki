_**Copy to a DBF or other file type**_<br>
COPY TO cFile [FIELDS FieldList]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Scope] [FOR lExpression1] [WHERE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TYPE CSV| SDF | [XLS | XLSX | ODS | FOX | VFP] <br>

_**Copy to a Delimited File**_<br>
COPY TO cFile [FIELDS FieldList]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Scope] [FOR lExpression1] [WHERE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[DELIMITED [WITH Delimiter | WITH BLANK | WITH TAB | WITH CHARACTER Delimiter]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[AS nCodePage]<br>

_**Copy to a File Type**_ (Version 2.0)<br>
COPY TO [cDatabase!]cFile [FIELDS FieldList]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Scope] [FOR lExpression1] [WHERE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TYPE CSV| SDF | [XLS | XLSX | ODS | FOX | VFP] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[AS nCodePage]<br>

### Status
Slated for after Version 1.0<br>

### Remarks
Creates a new table or file from the contents of the currently selected file.<br>

### Parameters
**cFile**<br>
Character literal of target table or file.<br>

**cTable!cFile** (Version 2.0)
Character literal of the target database and table name.  Supports creation of a new table in a SQL database.<br>

**FIELDS FieldList**<br>
Characcomma-delimitedma delimited list of fields to append into.<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br>

**DELIMITED**<br>
Delimited files are assumed as .txt unless otherwise specified.  If DELIMITED WITH is omitted, then the default delimiter is a comma.  Character fields are also delimited with double quotes.<br>

**DELIMITED WITH Delimiter**<br>
Allows specification of a different field character delimiter.<br>

**DELIMITED WITH BLANK**<br>
Specifies that fields are delimited with blanks instead of commas.<br>

**DELIMITED WITH TAB**<br>
Specifies that fields are delimited with tabs instead of commas.<br>

**DELIMITED WITH CHARACTER Delimiter**<br>
Specifies that fields are delimited with the included character literal.<br>

**TYPE**<br>
Character literal that specifies source file type.  The following types are recognized.<br>

<b>Type | <b>Description
-- | --
<b>CSV | Comma separated values.    Like a DELIMITED file, the first row contains field names and is   discarded.
<b>SDF | System Data Format file.  Fields are a fixed width format in a   similar manner to a JAXBase table.    Dates are in yyyyMMdd format and DateTime values are in   yyyyMMddTHHmmss format.
<b>XLS | An older Excel spreadsheet file.
<b>XLSX | A modern Excel spreadsheet file.
<b>ODS | An Open Document Spreadsheet file.
<b>FOX | A FoxPro 2.6 compatible table.
<b>VFP | A Visual FoxPro 9 compatible table.

<br>

**AS CodePage** (Version 2.0)<br>
Specifies the Code Page of the source file.<br>


### Example
>`* Demonstrate COPY TO`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`COPY TO TEST_XLS TYPE XLS FOR Precinct=203`<br>


### Note
If an error occurs trying to write the file, an error is generated.<br>

If the destination file exists, it will be overwritten.<br>

Writing to a worksheet writes the data to the default sheet name.<br>

A CSV file will have the JAXBase field names in the first row with character data delimited with quotes.<br>

MEMO, GENERAL, or BLOB fields will not be written, but any valid expression that evaluates to less than 255 characters will be written.  Expressions 255 characters or greater will generate an error.<br>

### See Also
[[APPEND FROM]] Command<br>
[[COPY FILE]] Command<br>
[[EXPORT]] Command<br>
[[IMPORT]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>

