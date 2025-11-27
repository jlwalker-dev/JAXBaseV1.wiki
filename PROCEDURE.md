PROCEDURE cName<br>


### Remarks
Creates a procedure for a program file to which it is associated.<br><br>

### Abbreviation
PROC<br><br>

### Parameters
**cName**<br>
Character literal used as the procedure name.<br><br>

### Example
>`* Demonstrate PROCEDURE`<br>
>`DO Test1`<br>
>`RETURN`<br>
>
>`PROCEDURE Test1`<br>
>`? "Procedure TEST1 executed"`<br>
>`RETURN`<br>
>`ENDPROCEDURE`<br>

 
### Note
A PROCEDURE code block, like LPROCEDURE is terminated with ENDRPOCEDURE, but JAXBase does not require the ENDPROCEDURE comman, and it is only included for readability.<br><br>

### See Also
[[DO Program]] Command<br>
[[LPROCEDURE]] Command<br>
[[User Defined Functions]]<br>
