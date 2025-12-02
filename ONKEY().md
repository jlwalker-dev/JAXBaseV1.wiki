ONKEY(cKey)<br>

### Remarks
Returns the command assigned to the event-handling command for ON KEY LABEL.<br><br>


### Parameters
**cKey**<br>
Character expression that specifies the key command in question.<br>

To return the command currently reserved to ALT F12, you will use one of the two forms:<br>

	? ONKEY("ALT+F12")
	? ONKEY("A+F12")

<br>

### Example

	* Demonstrate ONKEY()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* Assign to F12 key which will be
	* available after the program ends
	ON KEY LABEL F12 ? "HELLO WORLD!"
	
	? ONKEY("F12")


### Return Value
Character<br><br>

### Note
This function is most often used when a module needs to turn off or reassign an event command for a short period of time.  It will save the current value of the event, assign it a new value, and when it's done, reassign the old value back.<br>

This is especially useful when you want to have a local error handler designed specifically for the code that is about to be run.<br>

If there is no command assigned to the specified event handler, ONKEY() returns the empty string.<br>

The following table describes the modifiers for a key that are accepted.<br>

Modifier | Description
-- | --
ALT+ | The ALT key is pressed along with the indicated key.
A+   | Same as ALT+ 
CTRL+ | The CTRL key is pressed along with the indicated key.
C+ | Same as CTRL+
SHIFT+ | The shift key is pressed along with the indicated key.
S+ | Same as SHIFT+

<br>Modifiers can be combined, such as C+ALT+F5 represents the CTRL and ALT key being pressed with the F5 key.<br><br>


### See Also
[[INKEY()]] Function<br>
[[LASTKEY()]] Function<br>
[[ON ERROR]] Command<br>
[[ON KEY LABEL]] Command<br>
