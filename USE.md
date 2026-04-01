**OPEN A DBF**<br>
USE [[cDatabase!]cTable] [IN nWorkArea] [SESSION nSessionID] [ALIAS cAlias]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[INDEX cIndex [ASCENDING | DESCENDING][, cIndex...]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[AGAIN] [EXCLUSIVE|SHARED] [NOUPDATE] <br>


**RETRIEVE DATA FROM A SQL TABLE** (Slated for Version 1.0)<br>
USE cDbName!Table [IN nWorkArea] [ALIAS cAlias] [WHERE lExpression] [NOUPDATE]<br><br>

### Status
ALIAS is slated for Version 0.6<br>
INDEX, SHARED are slated for Version 0.8<br>
AGAIN, NOUPDATE are slated for Version 1.0<br><br>

### Remarks
The first command opens a local DBF table while the second command retrieves records from a SQL database table.<br><br>

### Parameters
**cDatabase!**<br>
Including a character literal for a database followed by an exclamation point indicates that the table to use is in a currently open SQL connection using that name.<br>

**cTable**<br>
Character literal of table to open.<br>

**IN nWorkArea**<br>
Numeric work area literal of table to use. 0 is current.<br>

**ALIAS cAlias**<br>
Character literal of alias to use for table or cursor.<br>

**SESSION nSessionID**<br>
Numeric session ID. 0 is current.<br>

**INDEX cIndex [ASCENDING | DESCENDING] [, cIndex…]**<br>
Character literal of one or more indexes to use and optionally set each to ASCENDING (default) or DESCENDING.<br>

**AGAIN**<br>
A DBF cannot be opened more than once unless it is SHARED and you use the AGAIN keyword on the subsequent USE commands.<br>

**EXCLUSIVE**<br>
Open the table for exclusive access.  Required if SET EXCLUSIVE is OFF and you do not wish to share the table.<br>

**SHARED**<br>
Open the table for shared access.  Required if SET EXCLUSIVE is ON and you wish to share the table.<br>

**NOUPDATE**<br>
Opens the table for READONLY access.<br><br>


### Example
>`* Demonstrate USE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata") ALIAS Polls`<br>
>`? ALIAS()`<br>
>`? DBF()`<br>
>`? RECNO()`<br>
>`? RECCOUNT()`<br>


### See Also
[[CREATE]]<br>
[[TABLEHEADER]]