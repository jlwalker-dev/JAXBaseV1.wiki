LPROCEDURE cName


Remarks
Creates a procedure for a program file to which it is associated.

Abbreviation
PROC

Parameters
Character literal used as the procedure name.

Example
* ---------------------------------------
* Parent.prg
* ---------------------------------------

DO child.prg

PROCEDURE Test1
? “Test 1 routine executed”
RETURN
ENDPROCEDURE

LPROCEDURE Test2
? “Test 2 routine executed”
RETURN
ENDPROCEDURE

* ---------------------------------------
* Child.prg
* ---------------------------------------
TRY
Do Test1
CATCH
? “Failed to call Test1 in Parent.prg”
ENDTRY

TRY
	Do Test2
CATCH
	? “Failed to call Test2 in Parent.prg
ENDTRY
RETURN

 
Note
A PROCEDURE code block, like LPROCEDURE is terminated with ENDRPOCEDURE, but JAXBase does not require the ENDPROCEDURE command as it is only included for readability.

See Also
PROCEDURE Command
DO Command
User Defined Functions
