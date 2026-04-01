AFIELDS(ArrayName [,nWorkArea | cAlias])<br>


### Remarks
Creates an array containing the structure of the table and returns the number of rows created.

### Parameters
**ArrayName**<br>
Name of the array to create and store the structure.<br>

**nWorkArea**<br>
A numeric expression for the workarea.<br>

**cAlias**<br>
A character expression for an open table or cursor alias.<br>


### Example
>`* Demonstrate the AFIELDS() function`<br>
>`CLOSE ALL`<br>
>`CLEAR ALL`<br>
>`USE (_JAXFolder+"data\phonebook")`<br>
>`AFIELDS(aStructure)`<br>

>`DISPLAY MEMORY LIKE aStructure		&& Returns field structure`<br>

### Returns
Numeric<br><br>

### Note
The array will contain the following information for each JAXBase field.<br>

Column | Data Type | Description
-- | -- | --
1 | Character | Field Name
2 | Character | Field Type – See JAXBase Field Types
3 | Numeric | Field Width
4 | Numeric | Precision (number of decimal places)
5 | Logical | .F.
6 | Logical | .F.
7 | Character | Empty String
8 | Character | Empty String
9 | Character | Empty String
10 | Character | Empty String
11 | Character | Empty String
12 | Character | Empty String
13 | Character | Empty String
14 | Character | Empty String
15 | Character | Empty String
16 | Character | Empty String
17 | Numeric | NextValue for autoincrementing (Slated for Version 2)
18 | Numeric | Step for autoincrementing (Slated for Version 2)

You can retrieve a SQL table's structure in JAXBase format or the native SQL format by using the AFIELDS() method in the SQL class.<br><br>

### See Also
[[ALEN()]] Function<br>
[[ALTER TABLE]] Command<br>
[[COPY STRUCTURE]] Command<br>
[[CREATE CURSOR/TABLE]] Command<br>
[[DIMENSION]] Command<br>
[[TABLEHEADER]]<br>
[[SQL Class]]<br>
[[JAXBase Field Types]]<br>
