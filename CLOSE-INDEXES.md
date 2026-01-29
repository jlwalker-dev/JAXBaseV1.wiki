CLOSE INDEXES [cIDX1 [,cIDX2 [,...]]]<br>


### Remarks
Close one or more indexes in the work area.  If none are open, it is ignored.<br><br>

### Parameters
**[cIDX1 [,cIDX2 [,...]]]**<br>
Optional list of character names of indexes to close.<br><br>

### Notes
If no IDX names are included, all non-registered indexes will be closed.<br>

This command will ignore registered indexes as their open status is controlled by the system.  To close a registered index, you must first unregister it from the DBF.<br><br>

### See Also
[[INDEX]]<br>
[[SET INDEX]]<br>
[[SET ORDER]]<br>
[[USE]]<br>
