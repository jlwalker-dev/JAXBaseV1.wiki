EOF([nWorkArea | cAlias])<br>


### Remarks
Returns true if the specified table is at the end of file.<br><br>

### Parameters
nWorkArea | cAlias
Optional work area or alias expression indicating which work area or alias to check.<br><br>



### Example
>`* Demonstrate EOF()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\counties")`<br>
>`? EOF()`<br>
>
>`GOTO BOTTOM`<br>
>`? EOF()`<br>
>`SKIP`<br>
>`? EOF()`<br>
>
>`SKIP -1`<br>
>`? EOF()`<br>


### Return Value
Logical<br><br>

### Note
EOF() returns true when the record pointer attempts to go past the last record of the file or indexed order.  For instance, when FIND(), LOCATE(), SEEK or SEEK() are unsuccessful (and SET NEAR is OFF).<br><br>

### See Also
[[BOF()]] Function<br>
[[GOTO]] Command<br>
[[SET NEAR]] Command<br>
[[SKIP]] Command<br>
