ON SHUTDOWN Command<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Executes a JAXBase Command when a program is being terminated.<br><br>

### Parameters
**Command**<br>
Any valid single-line JAXBase command<br><br>

### Example
>ON SHUTDOWN DO CleanUp.prg


### See Also
The ON SHUTDOWN command cannot execute any multi-line command, such as DO WHILE/ENDDO, but can be used to execute a program or procedure.<br>

Issuing ON SHUTDOWN with no parameters disables the command.<br>


