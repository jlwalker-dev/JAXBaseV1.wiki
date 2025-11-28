SET ASSERTS ON|OFF [WITH NODIALOG]


Remarks
Specifies if ASSERT commands are evaluated or ignored.
Parameters
ON
Specifies that assert commands are evaluated.

OFF
Specifies assert commands are ignored (default).

WITH NODIALOG
Specifies that if assert commands are evaluated, that the Assert Dialog is not displayed.

Example
SET ASSERTS		&& default is OFF
SET ASSERTS ON	&& ASSERT commands will now be active

* Activate asserts with NODIALOG option
SET ASSERTS ON WITH NODIALOG

SET ASSERTS ON	&& Resets assert command to use dialog

Note
If ASSERTS are set ON and NODIALOG then if TALK is set on, the message is still sent to the active console, but execution continues.  This feature is designed for use in automated testing.

To reset ASSERTS to ON with DIALOG, omit the WITH NODIALOG clause.

See Also
ASSERT Command
SET INPUT Command

