BEGIN [TRANSACTION]<br>


### Remarks
Puts the current SQL Database into transaction mode, allowing you to ROLLBACK or COMMIT the changes.   JAXBase tables are not affected by transactions.<br>

### Abbreviation
BEG<br>

### Note
If TRANSACTION is omitted, it is assumed.<br>

The COMMIT() and ROLLBACK() functions allow you to manage the transaction directly.  If you do not use them, then when the ENDTRANSACTION command is executed, a commit will be sent.  If the commit fails, an error will be generated, and the transaction will be automatically rolled back.<br>

The SQL Class can also be used to generate and manage transactions.<br>

SQLTest.prg in the TOOLS folder demonstrates working with a SQL backend database.<br>

### See Also
[[COMMIT()]] Function<br>
[[ROLLBACK()]] Function<br>
[[ENDTRANSACTION]] Command<br>
[[SQL Class]]<br>
