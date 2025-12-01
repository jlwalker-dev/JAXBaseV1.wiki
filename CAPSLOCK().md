CAPSLOCK(lExpression)<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Returns current CAPS LOCK mode and optionally sets it.<br><br>

### Parameters
**lExpression**<br>
Logical expression that turns CAPS LOCK on when true (.T.) and off when false (.F.).<br><br>

### Example
>`* Demonstrate CAPSLOCK()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`glOldCapsLock=CAPSLOCK()`<br>
>
>`glNewCapsLock=CAPSLOCK(!glOldCapsLock)`<br>
>
>`? glOldCapsLock, glNewCapsLock`<br>


### Return Value
Logical<br><br>

### Note
If you do not include an argument with CAPSLOCK(), it will simply return the CAPS LOCK state.<br><br>

### See Also
[[INSMODE()]] Function<br>
[[NUMLOCK()]] Function<br>
