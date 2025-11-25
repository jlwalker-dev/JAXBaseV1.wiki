COPY STRUCTURE TO cTableTo [FIELDS FieldList] [DATABASE cDBName] [OVERWRITE]<br>


### Status
Slated for Version 1<br>

### Remarks
Copy the currently open table structure to a new DBF or SQL Table.<br>

### Parameters
**cTableTo**<br>
Character literal of target table. <br>

**FIELDS FieldList**<br>
Optional comma-delimited character field literals.<br>

**DATABASE cDBName**<br>
Optional character literal of database alias to send the new structure to create a SQL table.<br>

**OVERWRITE**<br>
Optional flag indicates if cTableTo exists, to overwrite it.<br>

### Example
>`* Demonstrate COPY STRUCTURE by copying`<br>
>`* the supplied polldata table to a file`<br>
>`* in the default directory.`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`COPY STRUCTURE TO poll2 OVERWRITE`<br>
>`USE poll2`<br>
>`LIST STRUCTURE`<br>

### Note
If the destination table exists and OVERWRITE is not included, an error is generated.<br>

JAXBase converts the fields in a specific manner, depending on the backend database engine, and may not create the best structure for SQL use.<br>

### See Also
[[COPY TABLE]] Command<br>
[[COPY TO ARRAY]] Command<br>
[[CREATE TABLE]] Command<br>
[[SQL Class]]<br>
