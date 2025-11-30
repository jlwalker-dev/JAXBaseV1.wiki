ALIAS([nWorkArea | cAlias])<br>


### Remarks
Returns the table alias of the current or specified work area.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>


**cAlias**<br>
Character expression indicating the alias to check.<br>


### Note
If a numeric workarea value is provided, it will check the indicated workarea in the current data session and return the alias of any open table or cursor, otherwise an empty string is returned.<br>

If the character alias is provided, it will act similar to the USED() function and check to see if that table alias is open in the current data session, returning it if found, otherwise an empty string is returned.<br>

### See Also
[[DBF()]] Function<br>
[[SELECT()]] Function<br>
[[USE]] Command<br>
[[SQL Class]]<br>
[[Alias Property]]<br>
