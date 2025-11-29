COMPILE(cCodeBlock)


Status
Slated for Version 0.6

Remarks
Compiles JAXBase source code into object code that can be placed into a class method or event using the MEUPDATE method in most user classes.

Parameters
cCodeBlock
A character string that contains valid JAXBase commands.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

aStr=COMPILE("DO TEST1")

FOR I=1 to len(aStr)
	?? ASC(SUBSTR(aStr,I,1)))
ENDFOR


Note
JAXBase allows on-the-fly updates to most events and methods in most user classes.  This is a drastic departure from most xBase dialects and is one of the many powerful features of JAXBase.


See Also
COMPILE Command
MEUPDATE method
