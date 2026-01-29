SET INDEX TO cIndex|nIndex [IN nWorkArea|cAlias] [SESSION nSessionID]<br>

### Remarks
Designates an index to open or set as the controlling index file for a table or cursor.<br><br>

### Parameters
**TO cIndex|nIndex**<br>
The name or number of the index to set.<br>

**IN nWorkArea|cAlias**<br>
Work area number or alias name to select.<br>

**SESSION nSessionID**<br>
Session ID to use.<br><br>

### Notes
If the SESSION is not specified or zero (0), the current session will be used.br>

If the work area is not specified or zero (0), the current work area is used.<br>

If the specified index is not open, an attempt will be made to open it.  If the index fails to open or does not exist, an error will be raiased.<br>

If the specified index is open, it will be selected.<br>

If the TO clause is not included or empty, the table will revert to its natural order without a controlling index.<<br><br>

### See Also
[[INDEX]] Command<br>
[[USE]] Command<br>