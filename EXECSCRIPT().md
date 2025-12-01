EXECSCRIPT(cExpression [eParameter1 [,eParameter2, ...]])<br>

### Remarks
Enables you to run a character expression holding multiple lines of JAXBase code.<br><br>

### Parameters
**cExpression**<br>
Character expression holding one or more lines of JAXBase source code.<br><br>

### Example
>`* Demonstrate EXECSCRIPT()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`aString="? [HELLO]"+chr(13)+"? [GOODBYE!]"`<br>
>`EXECSCRIPT(aString)`<br>


### Return Value
If the script has a RETURN statement, the value passed back will be returned, otherwise a value of true (.T.) is returned.<br><br>

### Note
Code executed by EXECSCRIPT() runs in its own program level, so local variables in the program with EXECSCRIPT are not accessible by the script being run.<br>

If you pass parameters using EXECSCRIPT() then the first line of executable code must be a parameter statement.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[LPARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[RETURN]] Command<br>
Macro Substitution]]<br>
