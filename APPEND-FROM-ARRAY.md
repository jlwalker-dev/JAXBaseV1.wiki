### Appending from DBF or Cursor
APPEND FROM cFile [FIELDS FieldList] [FOR lExpression] <br>
[AS nCodePage]<br><br>

### Appending from Plain Delimited Text File
APPEND FROM cFile [FIELDS FieldList] [FOR lExpression] [AS nCodePage]<br>
[DELIMITED [WITH Delimiter | WITH BLANK | WITH TAB | WITH CHARACTER Delimiter]]<br>
	[AS nCodePage]<br><br><br>


### Appending from File of TYPE
APPEND FROM cFile [FIELDS FieldList] [FOR lExpression]<br>
[TYPE CSV| SDF | [XLS | XLSX | ODS [SHEET cSheetName]] <br>
[AS nCodePage]<br><br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Appends from an ALIAS, or closed DBF file if TYPE is omitted, otherwise appends from the TYPE of external file specified. <br><br>


### Parameters
**cFile**
Character literal of source file.`<br>

**FIELDS FieldList**
Character literal comma delimited list of fields to append into.`<br>

**FOR lExpression**
Logical expression filtering the records being appened.<br>

**DELIMITED**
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

Type | Description
-- | --
CSV | Comma separated values.    Like a DELIMITED file, the first row contains field names and is   discarded.
SDF | System Data Format file.  Fields are a fixed width format in a similar manner to a JAXBase table.  Dates are in yyyyMMdd format and DateTime values are in   yyyyMMddTHHmmss format.
XLS | An older Excel spreadsheet file.
XLSX | A modern Excel spreadsheet file.
ODS | An Open Document Spreadsheet file.

**SHEET cSheetName**<br>
Specifies the spreadsheet tab to append from.<br>

**AS CodePage (Version 2.0)**<br>
Specifies the Code Page of the source file.<br>

### Example
>`* Demonstrate APPEND FROM`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE TEST_DELIMITED (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\import\PEOPLE_DELIMITED.TXT") DELIMITED`<br>
>`USE`<br>
>
>`CREATE TABLE TEST_TAB (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\import\PEOPLE_TAB.TXT") DELIMITED WITH TAB`<br>
>`USE`<br>
>
>`CREATE TABLE TEST_SDF (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\import\PEOPLE_SDF.TXT") TYPE SDF`<br>
>`USE`<br>
>
>`CREATE TABLE TEST_CSV (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\import\PEOPLE.CSV") TYPE CSV`<br>
>`USE`<br>
>
>`CREATE TABLE TEST_XLS (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\data\PEOPLE.XLS") TYPE XLS`<br>
>`USE`<br>
>
>`CREATE TABLE TEST_ODS (Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\data\PEOPLE_DELIMITED.ODS")`<br>
>`USE`<br><br>


### Note
You cannot append from a table in a SQL database, but you can SELECT from a SQL table to a cursor and append to a DBF.<br>

You cannot APPEND directly onto a SQL Table.  You can SELECT an empty cursor (SELECT * FROM table WHERE 1=2), APPEND to that cursor, and then use the UPDATE FROM Command to copy the cursor into the SQL table.<br>

If a table name is specified and there is no matching alias, then JAXBase will attempt to find the table in the path list if a path was not specified with the name.<br>

Any fields that do not match the FIELDS FieldList parameter are ignored.<br>

It is important to have good error checking in case if a rule is violated in a SQL table, or a CANDIDATE index is violated in a DBF, causing an error to be generated.<br><br>

### See Also
[[COPY FILE]] Command<br>
[[COPY TO]] Command<br>
[[EXPORT]] Command<br>
[[GETCP()]] Function<br>
[[IMPORT]] Command<br>
[[SET DEFAULT TO]] Command<br>
[[SET DELETED]] Command<br>
[[SET PATH TO]] Command<br>
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>
[[UPDATE Method]]<br>
[[SQL Class]]

