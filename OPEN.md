OPEN DATABASE AliasName [USING cExpr] [NOUPDATE]<br>

### Status
Slated for Version 0.8<br><br>

### Remarks
Opens a backend SQL database connection for use in JAXBase.<br><br>

### Parameters
**AliasName**<br>
Indicates that the database should be referenced using the provided alias name.  All database and table alias names must be unique.<br>

**USING**<br>
The connection string expression following the USING command is used to open the SQL connection.  If there is no USING command, then the system relies on a previous SET SQLCONNECTION command for connection information, but if SQLCONNECTION information is null or blank, an error is generated.

**NOUPDATE**
Marks a database connection as read-only and will not allow changes to be sent back through that connection.<br><br>

### Example
>`* OPEN THE DATABASE`<br>
>`USE DATABASE JAXCorp`<br>
>
>`* GET THE OFFICERS TABLE`<br>
>`JC.EXEC("SELECT * FROM OFFICERS","results")`<br>
>
>`* UPDATE THE JOHN SMITH RECORD`<br>
>`IF USED("results")`<br>
>`	SELECT results`<br>
>`	LOCATE FOR NAME="JOHN SMITH"`<br>
>`	IF FOUND()`<br>
>`		REPLACE POSITION WITH "CEO"`<br>
>`	ENDIF`<br>
>
>`	* UPDATE THE OFFICERS TABLE AND `<br>
>`	UPDATE TABLE`<br>
>`ENDIF`<br>
>
>`* CLOSE THE DATABASE CONNECTION`<br>
>`CLOSE DATABASE JAXCorp`<br>


 
### Note
To access the data in a database table, you will first need to use a SELECT statement and place the information into a local table or cursor.  <br>

If you save to a table, any changes to the database would need to be done manually standard SQL commands, such as UPDATE, INSERT, or DELETE.<br>

If you save the results of a SELECT query to a cursor, you can use the UPDATE TABLE command to push changes back to the database in bulk.  Using the UPDATE TABLE command against cursors created using JOIN, UNION, or sub-queries will raise an error.  Only field names that exist in the table will be used in an UPDATE TABLE command.  Issuing a REFRESH TABLE command will refresh one or more records from the database table (erasing any changes made to the refreshed records).<br>

You can find several programs demonstrating how to use a SQL backend in the EXAMPLES folder.<br>

### See Also
[[CREATE CURSOR/TABLE]] Command<br>
[[CREATE DATABASE]] Command<br>
[[REFRESH TABLE]] Command<br>
[[UPDATE TABLE]] Command<br>
[[DATABASE()]] Function<br>
[[Database Class]]<br>
[[Table Class]]<br>
[[SQL Class]]<br>
