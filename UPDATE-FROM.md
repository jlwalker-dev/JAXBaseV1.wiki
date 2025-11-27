UPDATE FROM nWorkArea | cAlias TO SQLTable<br>


### Status
Slated for Version 1<br><br>

### Remarks
Updates a SQL Table using records from the indicated alias or work area.<br><br>

### Parameters
**FROM nWorkArea | cAlias**<br>
Numeric work area literal or character literal for alias name of an open table or cursor.  0 is the current work area.<br><br>

**TO SQLTable**<br>
Character literal specifying the name of the SQL table to update.  <br><br>

### Example
>`* Assumes a SQL Database has been opened and`<br>
>`* that it contains a table that has the same`<br>
>`* field names and compatible types as the `<br>
>`* TEST_CSV table created here.`<br>
>`CREATE TABLE TEST_CSV (PKEY C(10), Name C(30), BirthDate D, Sex C(1), Height N(4,1))`<br>
>`APPEND FROM (_JAXFolder+"samples\data\PEOPLE.CSV") TYPE CSV`<br>
>
>`* Insert code to create valid Primary Key values for PKEY`<br>
>`* in each record.  If the primary key matches an existing`<br>
>`* primary key, that record's fields will be overwritten`<br>
>`* with the fields from the table.  If the primary key`<br>
>`* does not match, then the record is appended to the table.`<br>
>
>`* Update the SQL Table`<br>
>`UPDATE FROM 0 TO MySQLTable`<br>


### Note
The FROM parameter is required.<br>

The FROM parameter of 0 means the current work area.<br>

**TO SQLTable** assumes the current database.  To specify the database, use the Database!Table naming format.<br>

### See Also
[[APPEND FROM]] Command<br>
[[OPEN DATABASE]] Command<br>
[[CREATE TABLE/CURSOR]] Command<br>
[[Moving Data To and From a SQL Database]]<br>
