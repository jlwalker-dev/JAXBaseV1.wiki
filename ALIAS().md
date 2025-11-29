ALIAS([nWorkArea | cAlias])


Remarks
Returns the table alias of the current or specified work area.

Parameters
nWorkArea
Numeric expression indicating the work area to check.


cAlias
Character expression indicating the alias to check.

Example









Note
If a numeric workarea value is provided, it will check the indicated workarea in the current data session and return the alias of any open table or cursor, otherwise an empty string is returned.

If the character alias is provided, it will act similar to the USED() function and check to see if that table alias is open in the current data session, returning it if found, otherwise an empty string is returned.

See Also
DBF( ) Function
SELECT( ) Function
USE Command
SQL Class
Alias Property
