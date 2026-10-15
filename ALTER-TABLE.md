ALTER TABLE TableName<br><br>
ADD|ALTER COLUMN FieldName FieldType [(nFieldWidth [,nPrecision])] <br>
[NULL | NOT NULL] [AUTOINC [NEXTVALUE nNextValue [STEP nStepValue]]]


### Status
NULL and AUTOINC support is slated for Version 2.0<br><br>

### Remarks
Use ALTER TABLE to change a field in a DBF table.<br><br>

### Abbreviation
ALT<br><br>

### Parameters
**ADD COLUMN**<br>
Command used to add a column to a table.<br>

**ALTER COLUMN**<br>
Command used to alter a column in a table.

**FieldName**<br>
Literal character name of field to add or alter.<br>

**FieldType**<br>
Literal character value indicating a JAXBase field type.  See [DBF Fields](https://github.com/jlwalker-dev/JAXBaseV1/wiki/ALTER-TABLE#_DBF_Fields)<br>

**nFieldWidth**<br>
Literal numeric value indicating width of the field.<br>

**nPrecision**<br>
Literal numeric value indicating of decimal points.<br>

**NULL | NOT NULL** (Slated for Version 2, ignored for now)<br>


**AUTOINC, NEXTVALUE, STEP**<br>
Used to alter an auto-increment field.  Step is ignored by the MySQL database engine and can only be altered with a direct call to the database as the step value is a global.



 
### Example
>`* Demonstrate ALTER TABLE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET SAFETY OFF`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE Test1 (Name C(20))`<br>
>`USE`<br>
>
>`ALTER TABLE Test1 ALTER COLUMN Name C(30)`<br>
>`ALTER TABLE Test1 ADD COLUMN Age N(3)`<br>
>
>`USE Test1`<br>
>`DISPLAY STRUCTURE`<br>

### Note
ALTER TABLE requires exclusive access to a table.  If the table being altered is open, even with an alias, it will be closed.<br>
If the table cannot be opened exclusively, an error is generated.<br>
Use the SQL class EXEC method to alter a table in a SQL database.<br><br>

### See Also
[[ADD TABLE]] Command<br>
[[AFIELDS()]] Function<br>
[[CREATE]] TABLE<br>
[[INDEX]] Command<br>
[[MODIFY STRUCTURE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SQL Class]]<br>