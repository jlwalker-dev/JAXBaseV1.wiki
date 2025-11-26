INSERT INTO cTable (FieldName1[, FieldName2, ...]) VALUES (eExpression1[, eExpression2, ...])<br>


### Remarks
Insert a record into a DBF table or SQL table.<br>

### Parameters
**cTable**<br>
Literal character name of DBF or SQL table to insert a record.<br>

**FieldName1[, FieldName2, …]**<br>
List of character literals specifying the field names to insert into.<br>

**eExpression1[, eExpression2…]**<br>
List of expressions specifying the values to place int the fields.<br>


### Example
>`* Demonstrate INSERT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE MyTable (FirstName C(30), LastName C(30), BirthDate D)`<br>
>`INSERT INTO MyTable (FirstName, LastName, BirthDate) VALUES ("JOHN","SMITH",{2001/07/15})`<br>
>`INSERT INTO MyTable (FirstName, LastName, BirthDate) VALUES ("JANE","SMITH",{2004/01/27})`<br>
>`INSERT INTO MyTable (FirstName, LastName, BirthDate) VALUES ("JACK","SMITH",{2025/12/30})`<br>
>`BROWSE
>
>`USE`<br>

 
### Note
Field and value counts must match if you include the VALUES clause.  If there is a difference between the number of each, an error is generated.<br>

Each value data type must be compatible with field types, otherwise an error is generated.<br>

An inserted record is appended to the end of a table and therefore acts much like the APPEND Command.<br>

If there are multiple rows in the array or JSON object, then a separate record will be inserted for each row.<br><br>


### See Also
[[APPEND]] Command<br>
[[GATHER]] Command<br>
[[SCATTER]] Command<br>
