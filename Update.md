UPDATE(cDestTable [, nControl])<br>

<br>

### Remarks
Takes the data from the current work area and attempts to update the table reference by cDestTable.<br>

<br>

### Parameters
**cDestTable**<br>
A character expression holding the name of the table in the current database to update.<br>

**nControl**<br>
Specifies actions to take with a primary key match or mismatch. Values can be combined as needed.<br>

Bit | Value | Action
 -- | -- | --
0   | 1   | Update if primary key matches
1   | 2   | Append if primary key does not match or primary key field not found in current work area
2   | 4   | Attempt to convert data if the there is a data type mismatch
3   | 8   | Stop if an error occurs due to trigger or constraint
4   | 16  | Perform an automatic transaction, roll back all updates if the process stops due to an error
5   | 32  | _unused_
6   | 64  | _unused_
7   | 128 | Perform a review, (ignore bit 4, perform actions, rollback changes regardless of outcome), return errors created in run

<br>

### Returns
Numeric - 0+ = success with number of records affected, -1 = Failure

<br>

### Notes
The AError will contain any errors encountered during processing.  Column 2 (line) will contain the record number of the source table where the error occurred.  Column 4 (procedure) will usually contain the name of the trigger or constraint that caused the failure.<br>

<br>

### See Also
[[EXEC]]<br>
<br>
[[SQL]] class<br>

