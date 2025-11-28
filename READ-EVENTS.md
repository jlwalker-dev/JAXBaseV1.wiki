READ [EVENTS]<br>


### Remarks
Causes JAXBase to start event processing.<br><br>

### Example
>`* Demonstrate READ EVENTS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`* Call a nonmodal form and wait for EXIT button`<br>
>`DO FORM (_JAXFolder+"examples\nonmodal.scx")`<br>
>`READ EVENTS`<br>


### Note
READ and READ EVENTS are equivalent.<br>

When READ EVENTS is issued in a program, execution pauses at that point and event processing begins.<br>

Only object methods and events and the code called from them are executed during event processing.<br>

JAXBase will allow an unlimited number of READ EVENTS to be active at one time.<br>

When CLEAR EVENTS is executed, the most recent READ EVENTS is cleared and event processing ends.  The program will continue with the command following READ EVENTS and commands will be processed until the end of the program or until processing returns to a previously set READ EVENTS. <br>

CLEAR EVENTS ALL will clear all READ EVENTS and event processing ends for the entire program until the next READ EVENTS is encountered.<br><br>



### See Also
[[CLEAR]] Commands<br>
[[DOEVENTS]] Command<br>
