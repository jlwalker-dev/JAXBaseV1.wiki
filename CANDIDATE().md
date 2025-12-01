CANDIDATE(nIndexNumber [,nWorkArea } cAlias])<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Returns a value of true (.T.) if the index is a candidate index.<br><br>

### Parameters
**nIndexNumber**<br>
Numeric expression indicating the index to use.  Any index in JAXBase can be marked as candidate indexes.<br>

**nWorkArea**<br>
Numeric expression indicating the work area.<br>

**cAlias**<br>
Character expression indicating the table alias to query.<br><br>


### Return Value
Logical<br><br>

### Note
If workarea and table alias are omitted, the current workarea is used.<br>

If nIndexNumber is less than 1, an error is generated.  If nIndexNumber goes beyond the scope of open indexes, it will return false (.F.).<br><br>


### See Also
[[INDEX]] Command<br>
