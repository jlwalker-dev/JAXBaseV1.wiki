TIMEZONE([nExpr])

### Remarks
The TIMEZONE() function returns information on the workstation's current timezone settings based on the [NODA .Net API](https://nodatime.org/).<br><br>

### Parameters
**nExpr**<br>
Optional numeric expression indicating what information to return based on the following values.<br>

Value | Type | Return Value Description
 -- | -- | --
0 | Character | Timezone ID - omitting the parameter is the same as 0
1 | Numeric | Timezone offset in seconds (-43,200 to +43,200)

<br>

### See Also
[[NODA()]] Function<br>
[[Building Time Zone Aware Applications]]<br>