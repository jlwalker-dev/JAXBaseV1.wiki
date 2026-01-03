NODA(nExpr)<br>

### Remakars
Returns the indicated NODA timezone in the format _Zone Name_ | _Offset_ (example: "America/Los_Angeles|-08:00")<br>

### Parameters
**nExpr**<br>
Numeric value starting at 1 indicating which timezone (in current list order) to return.  

### Notes
The order may change over time, and the NODA() function is used simply to return the list as it is stored in the API.<br>

If nExpr is greater than the number of items in the list, an empty string is returned.<br><br>

### See Also
[[GETTZ()]] Function<br>
[[GETOFFSET()]] Function<br>
