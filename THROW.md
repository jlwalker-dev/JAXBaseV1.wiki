THROW nError [, cMessage]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Allows you to create a custom error message.<br><br>

### Parameters
**nError**<br>
Numeric expression between 7000 and 7999.<br>

**cMessage**<br>
Character expression containing the user defined message.<br><br>

### Example
>`* Demonstrate THROW`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`TRY`<br>
>`	THROW 0, "TEST ERROR"`<br>
>`CATCH TO loErr`<br>
>`	? loErr.ErrorNo,loErr.Message`<br>
>`ENDTRY`<br>


### Note
If the nError is less not between 7000 and 7999 then it defaults to 7999.<br>

The original values in nError and cMessage are written out to the active log file.<br><br>

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>
[[ERROR Event]]<br>
