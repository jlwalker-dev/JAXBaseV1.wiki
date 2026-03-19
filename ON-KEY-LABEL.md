ON KEY LABEL <key> Command

### Status
Slated for Version 1.0

### Remarks
Executes a JAXBase Command when the designated key is pressed and released.

### Parameters
**<key>**
A key label as described in [[Using Keyboard Commands]]<br><br>

**Command**
Any valid single-line JAXBase command<br><br>

### Example
>`* The command will execute when you release the key combination`<br>
>`ON KEY LABEL ALT+F5 ? "You hit the ALT F5 Key!"`


### Notes
The ON ESCAPE command cannot execute any multi-line command, cush as DO WHILE/ENDDO.<br>

Issuing ON KEY LABEL <key> with no command disables that label command.<br>  Issuing ON KEY LABEL by itself will clear all defined ON KEY LABEL commands.

