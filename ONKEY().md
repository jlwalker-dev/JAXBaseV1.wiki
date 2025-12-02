ONKEY(cKey)

Remarks
Returns the command assigned to the event-handling command for ON KEY LABEL.


Parameters
cKey
Character expression that specifies the key command in question.

To return the command currently reserved to ALT F12, you will use one of the two forms:
? ONKEY("ALT+F12")
? ONKEY("A+F12")

Example
* Demonstrate ON()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* Assign to F12 key which will be
* available after the program ends
ON KEY LABEL F12 ? "HELLO WORLD!"

? ONKEY("F12")


Return Value
Character

Note
This function is most often used when a module needs to turn off or reassign an event command for a short period of time.  It will save the current value of the event, assign it a new value, and when it's done, reassign the old value back.

This is especially useful when you want to have a local error handler designed specifically for the code that is about to be run.

If there is no command assigned to the specified event handler, ONKEY() returns the empty string.

The following table describes the modifiers for a key that are accepted.

Modifier | Description
-- | --
ALT+ | The ALT key is pressed along with the indicated key.
A+   | Same as ALT+ 
CTRL+ | The CTRL key is pressed along with the indicated key.
C+ | Same as CTRL+
SHIFT+ | The shift key is pressed along with the indicated key.
S+ | Same as SHIFT+

Modifiers can be combined, such as C+ALT+F5 represents the CTRL and ALT key being pressed with the F5 key.


See Also
INKEY() Function
LASTKEY() Function
ON ERROR Command
ON ESCAPE Command
ON KEY Command
ON KEY LABEL Command
