ZAP [IN nWorkArea | cAlias [SESSION nSessionID]]<br>


### Remarks
Removes all records from a table and causes all open indexes to be reindexed.<br><br>

### Parameters
**IN nWorkArea | cAlias**<br>
Indicates which work area or alias to use.  0 is the current work area.<br>

**Session nSessionID**<br>
Indicates in which session the work area or alias is located.<br><br>

### Note
ZAP is the same thing as DELETE ALL followed by PACK, but ZAP is faster.<br>

A table must be used in EXCLUSIVE mode to ZAP, otherwise an error is generated.<br>

You cannot ZAP a cursor that is in READONLY mode.<br>

Any open indexes will be recreated.<br><br>


### See Also
[[DELETE]] Command<br>
[[PACK]] Command<br>
