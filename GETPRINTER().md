GETPRINTER()


Status
Slated for Version 1.0

Remarks
Allows the user to select a printer from the available printers and returns a PRINTER class object for the selected printer.

Example
* Demonstrate GETPRINTER()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

oPrt=GETPRINTER()
IF VARTYPE(oPrt)="O"
	? oPrt.Name
ELSE
	? "User did not select a printer"
ENDIF


Return Value
JAXBase Printer object

Note
If a printer is not selected, a .NULL. is returned.

See Also
APRINTERS() Function
SET PRINTER Command
