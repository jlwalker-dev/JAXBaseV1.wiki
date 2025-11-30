ADATABASES(ArrayName)<br>


### Remarks
Returns a two-dimensional array containing the names of open databases in column one, the Server\Instance name in column two, and the database version in column three.<br><br>

### Parameters
**ArrayName**<br>
Name of the array to place the results.<br>

### Example
>`* Get a list of all open databases`<br>
>`nCount=ADATABASES(aDBList)`<br>
>`DISPLAY MEMORY LIKE aDBList`<br>


### Return Value
Numeric<br><br>

### Note
If the array does not exist, it is created.  If the name exists, it is overwritten and the corresponding number of rows added.  If no databases are open, the array is not create and if the name exists, it is not altered.<br><br>

### See Also
[[CREATE DATABASE]] Command<br>
[[DISPLAY DATABASE]] Command<br>
[[LIST DATABASE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SQL Class]]<br>
