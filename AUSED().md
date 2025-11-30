AUSED(ArrayName [, cTableName] [, nDataSessionNumber] [, lSorted])<br>


### Remarks
Places table aliases, table names, and work areas for a data session into an array.  Returns the number of rows created.<br>

### Parameters
**ArrayName**<br>
Name of the array that will hold the returned results.<br>

**cTableName**<br>
Character expression for the table name to use in the search. Valid expressions are file name stem, and a Fully Qualified File Name (FQFN).<br>

### nDataSessionNumber
Numeric expression for the data session to interrogate. 0 or a negative number represents the current data session.<br>

**nSorted**<br>

Value | Description
-- | --
0 | Lists work areas in order they were opened
1 | Lists work areas in order (1 – n)
2 | Lists work areas in order of last update

### Example
>`* Demonstrate AUSED()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`SELECT FROM (_JAXFolder+"data\counties") WHERE State="CT" ALIAS CT`<br>
>`SELECT FROM (_JAXFolder+"data\counties") WHERE State="VA" ALIAS VA`<br>
>`SELECT FROM (_JAXFolder+"data\counties") WHERE State="CT" ALIAS SC`<br>
>`USE (_JAXFolder+"data\phonebook")`<br>
>
>`AUSED(laMatches,"counties")`<br>
>`DISPLAY MEMORY LIKE laMatches`<br>

### Return Value
Numeric<br>

### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

AUSED returns an array with a row for each match where the first column is the table alias, and the second column is the work area it is in.<br>

If a FQFN is given, then only tables that are a match to that exact FQFN are returned.  If just a file stem, then any match for files or SQL table names are returned.<br>

AUSED returns an array with the following columns.<br>

Column | Description
-- | --
1 | Alias name
2 | Work area number
3 | Data session number
4 | Database name or empty string
5 | Table name (If a DBF, returns the fully qualified file   name) or an empty string if not attached to a specific table.
6 | Sortable encoded string indicating the date and time   the table was opened*
7 | Sortable encoded string indicating the date and time   the table was last updated*

* The sortable encoded string representing date and time is unique for each run-time session across all threads in the application.<br>

### See Also
[[ALIAS()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SYSID()]] Function<br>
[[SET]] DATASESSION Command<br>
[[USE]] Command<br>
