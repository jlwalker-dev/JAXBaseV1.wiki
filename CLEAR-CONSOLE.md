CLEAR CONSOLE [cConsoleName]<br>


### Remarks
Like the CLEAR command but specifies which console to clear.  If the named console does not exist, an error is generated.<br>

### Parameters
**cConsoleName**<br>
Literal name expression specifying the console to clear.<br>


### Example
>`* Demonstrate CLEAR CONSOLE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR CONSOLE`<br>


### Note
If a console name is not provided, the DEFAULT console is assumed.<br>

On Windows, only the DEFAULT console can be created.  Version 2.0 is expected to address this shortcoming.<br>
