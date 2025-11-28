READ [EVENTS]


Remarks
Causes JAXBase to start event processing.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* Call a nonmodal form and wait for EXIT button
DO FORM (_JAXFolder+"examples\nonmodal.scx")
READ EVENTS


Note
READ and READ EVENTS are equivalent.

When READ EVENTS is issued in a program, execution pauses at that point and event processing begins.

Only object methods and events and the code called from them are executed during event processing.

JAXBase will allow an unlimited number of READ EVENTS to be active at one time.

When CLEAR EVENTS is executed, the most recent READ EVENTS is cleared and event processing ends.  The program will continue with the command following READ EVENTS and commands will be processed until the end of the program or until processing returns to a previously set READ EVENTS. 

CLEAR EVENTS ALL will clear all READ EVENTS and event processing ends for the entire program until the next READ EVENTS is encountered.



See Also
CLEAR Commands
DOEVENTS Command
