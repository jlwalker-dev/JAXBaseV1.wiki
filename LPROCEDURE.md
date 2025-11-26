LPROCEDURE cName<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Creates a procedure that is local to the object or program file to which it is associated, and makes it so that the procedure cannot be called by code outside the object or program file.<br><br>

### Abbreviation
LPROC<br><br>

### Parameters
Character literal used as the procedure name.<br><br>

Example
>`* ---------------------------------------`<br>
>`* Parent.prg`<br>
>`* ---------------------------------------`<br>
>
>`DO child.prg`<br>
>
>`PROCEDURE Test1`<br>
>`? "Test 1 routine executed"`<br>
>`RETURN`<br>
>`ENDPROCEDURE`<br>
>
>`LPROCEDURE Test2`<br>
>`? "Test 2 routine executed"`<br>
>`RETURN`<br>
>`ENDPROCEDURE`<br>
>
>
>`* ---------------------------------------`<br>
>`* Child.prg`<br>
>`* ---------------------------------------`<br>
>`TRY`<br>
>`	Do Test1`<br>
>`CATCH`<br>
>`	? "Failed to call Test1 in Parent.prg"`<br>
>`ENDTRY`<br>
>
>`TRY`<br>
>`	Do Test2`<br>
>`CATCH`<br>
>`	? “Failed to call Test2 in Parent.prg`<br>
>`ENDTRY`<br>
>`RETURN`<br>

 
### Note
A LPROCEDURE code block, like PROCEDURE can be terminated with ENDRPOCEDURE, but JAXBase does not require the ENDPROCEDURE command and it is only included for readability.<br>

### See Also
[[DO Commands]]<br>
[[PROCEDURE]] Command<br>
[[User Defined Functions]]<br>
