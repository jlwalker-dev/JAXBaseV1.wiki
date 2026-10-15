INDEX ON eExpression TO cFile <br>
&nbsp;&nbsp;&nbsp;&nbsp;[COLLATE cCollateSequence] [FOR lExpression]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[ASCENDING | DESCENDING] [UNIQUE | PRIMARY | CANDIDATE] [NOCASE] [REGISTER]<br>

### Remarks
Creates an index file (IDX)<br><br>

### Parameters
**ON eExpression**<br>
Creates an index based on the given expression.<br>

**TO cFile**<br>
Saves the index using the character literal expression as the file stem.<br>

**COLLATE cCollateSequence** (Version 2.0)<br>
Character literal expression indicating <br>

**FOR lExpression**  (Version 1.0)<br>

**ASCENDING | DESCENDING**<br>
Indicates whether the index is in Ascending (default) or Descending order.<br>

**UNIQUE | PRIMARY | CANDIDATE** (Version 0.8)<br>
The UNIQUE keyword will create an index that only inserts the first record that matches the key, while the CANDIDATE keyword prevents duplicate keys from being inserted into the table.  If a IDX index is used, it must be open whenever a record is added or a key field is altered, otherwise the index will not correctly deal with new or changed keys.<br>

A PRIMARY key is a UNIQUE index record that does not accept NULL values, similar to how JAXBase handles MySQL primary indexes.<br>

When a PACK statement is run against a table, all open and registered indexes are automatically reindexed.  If a record is marked for deletion, a SEARCH will always locate it if matched, but a LOCATE statement will not.<br>

**NOCASE** (Version 0.8)<br>
Traditional XBase languages have typically been incompatible with how a SQL database works in a few respects when dealing with indexes.  One major incompatibility is that a XBase index tends to be case-sensitive while SQL indexes tend to be case-insensitive for character data.  The NOCASE parameter tells JAXBase to build an index that is case-insensitive.  If the eExpression is not character based (CHAR, VARCHAR, VARBINARY, VARCHAR (Binary)) then an error is raised.<br>

When a SEEK is performed on an index that has been created with the NOCASE parameter, the key search is done on a case-insensitive basis.<br>

**REGISTER**<br>
Register this index with the JAXBase table.  <br>


### Example
>`* Demonstrate INDEX`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\phonebook")`<br>
>`INDEX ON name to phonebook_name_nocase NOCASE`<br>
>`? SEEK("smith"), LastName	&& Displays ".T. Smith"`<br>


### Note
When an index is created, any other open indexes remain open, but after the indexing is completed, the newly created index is now the controlling index.<br>

When a simple index (IDX File) command is executed, if the IDXFileName already exists, it will overwrite the old file.  If you run the index command against a CDX file with a similar name, it too will overwrite the old named index.<br>

You cannot index a memo, general, blob, or JASON field unless you take some sort of subset of the data from the field, such as the following being used against a memo field named TextData.<br>

INDEX ON MLINE(TextData,1) TO TextData_Line1<br>
INDEX ON JSON(TextData,"Name") TO TextData_Name<br>

All index expressions are limited to 254 characters.<br>

Registered index names are saved to the disk in the format of DBFFileName_IndexName.idx and are automatically opened when a table is opened.  If a registered index cannot be opened, the appropriate error will be generated (1601 – 1604).  <br>

Registered indexes will only close when the table is closed. <br>

A registered index can be referenced either by the full file name or just the name given in the INDEX command.  If an index called NAME is registered with a table called Company, the index file will be called COMPANY_NAME.IDX and if the SET ORDER command for that index can be as follows.<br>
&nbsp;&nbsp;&nbsp;&nbsp;SET INDEX TO NAME<br>
&nbsp;&nbsp;&nbsp;&nbsp;SET INDEX TO COMPANY_NAME<br>
 
### See Also
[[CANDIDATE()]] Function<br>
[[UNIQUE()]] Function<br>
[[COPY INDEXES]] Command<br>
[[DESCENDING()]] Function<br>
[[ASSQL()]]<br>
[[FOR()]] Function<br>
[[INDEXSEEK()]] Function<br>
[[KEY()]] Function<br>
[[MDX()]] Function<br>
[[NDX()]] Function<br>
[[ORDER()]] Function<br>
[[PRIMARY()]] Function<br>
[[SET INDEX]] Command<br>
[[SORT]] Command<br>
