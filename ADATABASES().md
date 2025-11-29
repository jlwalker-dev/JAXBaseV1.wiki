ADATABASES(ArrayName)


Status
Slated for Version 0.6

Remarks
Returns a two dimensional array containing the names of open databases in column one, the Server\Instance name in column two, and the database version in column three.

Parameters
ArrayName
Name of the array to place the results.

Example
* Get a list of all open databases
nCount=ADATABASES(aDBList)
DISPLAY MEMORY LIKE aDBList


Return Value
Numeric

Note
If the array does not exist, it is created.  If the name exists, it is overwritten and the corresponding number of rows added.  If no databases are open, the array is not create and if the name exists, it is not altered.

See Also
CREATE DATABASE Command
DISPLAY DATABASE Command
LIST DATABASE Command
OPEN DATABASE Command
SQL Class
