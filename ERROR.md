ERROR [nExpression]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Forces the generation of the specified JAXBase error.<br><br>

### Parameters
**nExpression**<br>
Numeric expression used to generate an error.  Default is 9000.<br><br>

### Example
>`* Demonstrate ERROR command`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`TRY`<br>
>`    ERROR 10<br>`<br>
>`CATCH TO loErr`<br>
>`    ? loErr.ErrorNo`<br>
>`ENDTRY`<br>

### Note
If an error handler is currently set, JAXBase will attempt to execute it.<br><br>

### See Also
[[Error Method]]<br>
[[DO CASE/CASE/OTHERWISE/ENDCASE]]<br>
[[[TRY/CATCH/FINALLY/ENDTRY]]<br>
