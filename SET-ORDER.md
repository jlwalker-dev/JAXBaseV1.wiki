SET ORDER TO [cIndex|nIndex] [WITH ASCENDING|DESCENDING] [IN nWorkArea|cAlias] [SESSION nSessionID]<br>

### Remarks
Designates a controlling index file or tag for a table or cursor.<br><br>

### Parameters
**TO [cIndex|nIndex]**<br>
The number or name of the index to set.<br>

**WITH ASCENDING | DESCENDING**<br>
Sets the order direction of the table and will override the order the index was built.  To set an index back to it's original order, SET the ORDER for that index again without the WITH clause.<br>

**IN nWorkArea|cAlias**<br>
Work area number or alias name to select.<br>

**SESSION nSessionID**<br>
Session ID to use.<br><br>


### Notes
If the SESSION is not specified, the current one is used<br>

If the work area is not specified, the current work area is used.<br>

If the specified index does not exist, an error is raised.<br><br>

### See Also
[[INDEX]] Command<br>
[[USE]] Command<br>
[[SET M through T]]<br>