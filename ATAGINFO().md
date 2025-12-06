ATAGINFO(ArrayName [, nWorkArea | cAlias [, DataSession]])<br>

### Remarks
Places the names of properties, procedures, and member objects for an object into an array.<br><br>

### Parameters
**ArrayName**<br>
Name of the array that will hold the names of the member properties, procedures, or objects.<br>

**nWorkArea | cAlias**<br>
Optional numeric expression for work area (ignored if less than 1) or character alias expression indicating what to interrogate. <br>

**DataSession**<br>
Optional numeric data session ID.  Ignored if less than 1.<br><br>

### Returns
Numeric<br><br>

### Notes
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

The array returned hold information on each open index.<br>

Column | Description
-- | --
1 | Index name handle 
2 | Type - REGULAR, UNIQUE, or CANDIDATE 
3 | Key expression
4 | For expression (filter)
5 | Direction: ASCENDING or DESCENDING
6 | Collation: MACHINE
7 | Registered flag: REGISTERED or empty string

<br>

The CANDIDATE type is only valid for registered indexes.<br>

Collation sequence requires Version 2, else it will be MACHINE.<br><br>

### See Also
[[INDEX]] Command<br>
[[NDX]] Function<br>
[[KEY]] Function<br>
