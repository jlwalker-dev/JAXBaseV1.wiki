UPDATE FROM nWorkArea | cAlias TO SQLTable


Status
Slated for Version 1

Remarks
Updates a SQL Table using records from the indicated alias or work area.

Parameters
FROM nWorkArea | cAlias
Numeric work area literal or character literal for alias name of an open table or cursor.  0 is the current work area.

TO SQLTable
Character literal specifying the name of the SQL table to update.  

Example
* Assumes a SQL Database has been opened and
* that it contains a table that has the same
* field names and compatible types as the 
* TEST_CSV table created here.
CREATE TABLE TEST_CSV (PKEY C(10), Name C(30), BirthDate D, Sex C(1), Height N(4,1))
APPEND FROM (_JAXFolder+"samples\data\PEOPLE.CSV") TYPE CSV

* Insert code to create valid Primary Key values for PKEY
* in each record.  If the primary key matches an existing
* primary key, that record's fields will be overwritten
* with the fields from the table.  If the primary key
* does not match, then the record is appended to the table.

* Update the SQL Table
UPDATE FROM 0 TO MySQLTable


Note
The FROM parameter is required.

The FROM parameter of 0 means the current work area.

TO SQLTable assumes the current database.  To specify the database, use the Database!Table naming format.

See Also
APPEND FROM Command
OPEN DATABASE Command
CREATE TABLE/CURSOR Command
Moving Data To and From a SQL Database
