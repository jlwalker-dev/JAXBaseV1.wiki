CREATE("I", cIndexName, cTableName, cExpression, cFilter, cAttributes)<br>

<br>

### Remarks
Creates a new index for a table in the current database.<br>

<br>

### Parameters
**"I"**, **"IDX"** or **"INDEX"** - indicates the creation of an index<br>

**cIndexName**<br>
Expression containing the name of the index to create.<br>

**cTableName**<br>
Expression containing the name of the table for which the index is created.<br>

**cExpression**<br>
The expression used to create the index.<br>

**cFilter**<br>
A filter limiting the records that appear in the index. (Not supported by MySQL)<br>

**cAttributes**<br>
Attributes to apply to the index.<br>

<br>

### Returns
Numeric - 0 if success, -1 if failure

<br>

### Notes
If the connection does not have authorization to perform the action, an error is added in AError and -1 is returned.<br>

If the index name already exists, the old one is dropped and the new one takes its place.<br>

You can only use column names in an index.  Unlike XBase, SQL typically does not allow expressions (e.g. LEFT(FIRST,3) or UPPER(TEST)) as an expression.  To obtain that type of granular capabilities, you can use a filter or use JAXBase code to narrow down the scope of what you are looking for once the data is brought into a cursor.<br>

Indexes are assumed to be in ascending order. To create a descending index, place (DESC) after each column that is to be in descending order.<br>

Examples Using (DESC)
Expression | Description
 -- | --
LAST (DESC), FIRST | Descending by last, but ascending by first
ENTRYDATE, EXITDATE (DESC) | Creates an index that lists by entrydate + exitdate descending.  If you have 4 people who have the same entry date, they will be ordered by the exit date in descending order (most recent first).

When naming an index, convention is to add "PK_" to the beginning of a primary key index, "UK_" to a unique index, and "IX_" to the beginning if other indexes.  While following this convention makes it easy for a SQL Developers to see what an index is for, JAXBase can provide information on each index using GETINDEX() negating the absolute need for following convention.<br>

The full convention used for indexes in SQL is to use the type (PK_, UK_ or IX_) followed by table and then column information.<br>

	
	CREATEINDEX("IX_CUSTOMERS_LAST_FIRST","CUSTOMERS","LAST,FIRST","","") -> CREATE INDEX IX_CUSTOMERS_LAST_FIRST ON CUSTOMERS(LAST,FIRST)
	CREATEINDEX("UX_CUSTOMERS_SSN","CUSTOMERS","SSN","","U") -> CREATE UNIQUE INDEX UX_CUSTOMERS_SSN ON CUSTOMERS(SSN)
	CREATEINDEX("IX_CUSTOMERS_BIRTHDATE_DESC_SSN","CUSTOMERS","BIRTHDATE (DESC),SSN","","") -> CREATE INDEX IX_CUSTOMERS_BIRTHDATE_DESC_SSN ON CUSTOMERS(BIRTHDATE (DESC),SSN)


<br>
Primary keys are special in that there can only be one primary key per table, and that the primary key most often means that the table records are ordered by that primary key.  However, some SQL engines need to have the primary key refreshed to reorder the table while others do it automatically.<br><br>

The filter expression is basically adding WHERE <expression> to the index.  The filter expression has limitations and the syntax is not exactly the same in all engines, but most will support certain expressions like LEFT(), RIGHT, LENGTH(), SUBSTR(), UPPER(), LOWER() and a few other common expressions in the where clause.  Check the documentation for the SQL engine you are targeting for more information.<br>

**Note:** As of June 2026, MySQL does not support a filter expression in indexes.<br>

The only attributes currently supported is "U" for Unique indexes and "P" for Primary indexes.<br>

<br>
CreateIndex does not handle FullText or other special index types.<br>

<br>





### See Also
[[Creating a Database]]<br>
[[Creating a Stored Procedure]]<br>
[[Creating a Table]]<br>
[[Creating a View]]<br>
<br>
[[SQL]] Class<br>
