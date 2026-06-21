_Not yet supported_ - When false (.F.), returns one result set at a time when processing multiple individual SELECT statements.<br>

Default is true (.T.) and all results are returned before returning control to the program.<br>

When multiple result sets are returned, each result set is placed in a separate cursor with incrementing numbers attached to the alias.<br>  

If no cursor name is provided then SQLResult is used.  If you have three result sets returned, then the cursor alias names will be:<br>

**SQLResult**<br>
**SQLResult1**<br>
**SQLResult2**<br>

<br>

### See Also
[[SQL]]<br>
