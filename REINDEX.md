REINDEX<br>


### Status
Slated for Version 1.0<br><br>

### Abbreviation
REIND<br><br>

### Remarks
Causes all open indexes to be recreated for the current work area.<br><br>

### Note
Indexes can become outdated.  REINDEX is used to bring them up to date.<br>

If UNIQUE, CANDIDATE, or DESCENDING keywords were used in the original indexing, they will carry over to the new index.<br>

The table must be open in EXCLUSIVE mode in order to issue the REINDEX command.<br>

### See Also
[[INDEX]] Command<br>
[[SET EXCLUSIVE]] Command<br>
[[SET INDEX]] Command<br>
[[USE]] Command<br>
