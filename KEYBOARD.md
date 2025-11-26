KEYBOARD cKeyValue [PLAIN] [CLEAR]<br>


### Status
Slated for Version 1.0<br>

### Remarks
Insert keystrokes into the keyboard buffer.<br>

### Abbreviation
KEYB<br>

### Parameters
**cKeyValue**<br>
Character expression that will be placed into the keyboard buffer.<br>

**PLAIN**<br>
If a key in the expression has an ON KEY LABEL definition, the definition is not triggered and the key's value is placed into the keyboard buffer instead.<br>

**CLEAR**
Clears all keys from the keyboard buffer<br>


### Example
>`* Demonstrate KEYBOARD`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`KEYBOARD "DIRECTORY"+CHR(13)`<br>


### Note
KEYBOARD is used to push keystrokes into the keyboard buffer to produce automation.<br><br>

### See Also
[[MOUSE]] Command<br>
[[CLEAR TYPEAHEAD]] Command<br>
