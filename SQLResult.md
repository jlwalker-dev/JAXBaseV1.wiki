### Remarks
Hold results from a query or command that has completed (successfully or not)

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | --
[[AError]] | Array | Y | Error information returned by the SQL engine
[[Database]] | Character | Y | Database affected
[[RowCount]] | Numeric | Y | Number of rows returned or affected
[[SQLStatement]] | Character | Y | Returns the SQL statement sent to the backend engine
[[Status]] | Numeric | Y | Current status of the SQL Execution<br>&nbsp;&nbsp;&nbsp;0 = Completed<br>&nbsp;&nbsp;&nbsp;1 = Executing<br>&nbsp;&nbsp;&nbsp;-1 = Failed
[[Table]] | Character | Y | When updating a single table, names the table that was affected


### Notes

<br>

### See Also
[[SQL]]<br>
[[Class Reference]]<br>
