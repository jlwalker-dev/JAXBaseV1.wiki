NAMING(cExpr, nNaming)


Status
Slated for Version 0.6

Remarks
Returns cExpr using JAXBase file naming indicated by nNaming.

Parameters
cExpr
Character expression to change case.

nNaming
Integer value for which naming rule to use.

Value | Description
-- | --
0 | Leave as is.  No   case changes
1 | Return string in upper case.
2 | Return string in lower case.
3 | Return string in lower case except for the following,   if they are alpha characters:   First character in the string   First character after any special character or space

Example
* Demonstrate Naming
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

cTest=_JAXFolder+"data\counties.dbf"
? NAMING(cTest,1)	&& Upper case
? NAMING(cTest,3)	&& Proper case


Return Value
Character

See Also
LOWER() Function
PROPER() Function
UPPER() Function
