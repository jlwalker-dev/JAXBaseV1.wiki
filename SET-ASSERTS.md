SET ASSERTS ON|OFF [WITH NODIALOG]<br>


### Remarks
Specifies if ASSERT commands are evaluated or ignored.<br><br>

### Parameters
**ON**<br>
Specifies that assert commands are evaluated.<br>

**OFF**<br>
Specifies assert commands are ignored (default).<br>

**WITH NODIALOG**<br>
Specifies that if assert commands are evaluated, that the Assert Dialog is not displayed.<br><br>

### Example
>`SET ASSERTS		&& default is OFF`<br>
>`SET ASSERTS ON	&& ASSERT commands will now be active`<br>
>
>`* Activate asserts with NODIALOG option`<br>
>`SET ASSERTS ON WITH NODIALOG`<br>
>
>`SET ASSERTS ON	&& Resets assert command to use dialog`<br>

### Note
If ASSERTS are set ON and NODIALOG then if TALK is set on, the message is still sent to the active console, but execution continues.  This feature is designed for use in automated testing.<br>

To reset ASSERTS to ON with DIALOG, omit the WITH NODIALOG clause.<br><br>

### See Also
[[ASSERT]] Command<br>
[[SET INPUT]] Command<br>

