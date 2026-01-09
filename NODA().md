NODA([nExpr|cExpr])<br>

### Remakars
Returns the indicated NODA timezone in the format _Zone Name_ | _Offset_ (example: _America/Los_Angeles|-08:00_)<br>

### Parameters
**nExpr|cExpr**<br>
Optional numeric or character values.  Numeric starts at 1 indicating which timezone (in current list order) to return.  Character expression is the full or partial name of the timezone to return (case-insensitive).

### Notes
The order may change over time, and the NODA() function is used simply to return the list as it is stored in the API.<br>

If nExpr is less than 1 or greater than the number of items in the list, an empty string is returned.<br>

When searching for a name, any spaces will be converted to an underscore to match the NODA list (example: "Los Angeles" becomes "Los_Angeles")<br>

Wildcards are not supported for name search.<br>

The first match is returned, so NODA("new") may return _Canada/Newfoundland|-12600_ rather than _America/New_York|-1800_.<br><br>

### See Also
[[TIMEZONE()]] Function<br>
[[Building a Time Zone Aware Application]]<br>
