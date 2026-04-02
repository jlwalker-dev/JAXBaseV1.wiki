### Remarks
Hold results from a query or command that has completed (successfully or not)

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | --
[[AError]] | Array | Y | Error information returned by the SQL engine
[[Database]] | Character | Y | Database affected
[[RowCount]] | Numeric | Y | Number of rows returned
[[RowsAffected]] | Numeric | Y | Number of rows affected
[[Table]] | Character | Y | Where appropriate, names the table that was affected

### Notes
This object is very useful when the SQL.Wait property is set to .F.

<br>

### See Also
[[SQL]]<br>
[[Class Reference]]<br>
