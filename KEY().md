KEY(nIndexNumber [, nWorkArea | cAlias])<br>


### Remarks
Returns the expression used to create the index order.<br><br>

### Parameters
**nIndexNumber**
Numeric expression indicating which index to interrogate from the index list.<br>

**nWorkArea**
Numeric expression indicating the work area to check.<br>

**cTableAlias**
Character expression indicating the alias of the table to check.<br><br>

### Example

* Demonstrate KEY()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
SET INDEX TO Counties_ByState
? KEY()


### Return Value
Character<br><br>

### Note
If nIndexNumber is less than 0, an error is generated, while 0 returns the index currently in control.<br>

If nIndexNumber is greater than the number of indexes open, the empty string is returned.<br>

If no index or alias parameter is given, the current work area is assumed.  If an alias is provided, and it is not found, an error is generated.<br><br>

### See Also
[[DESCENDING()]] Function<br>
[[INDEX]] Command<br>
[[REINDEX]] Command<br>
[[SET INDEX]] Command<br>
[[USE]] Command<br>
