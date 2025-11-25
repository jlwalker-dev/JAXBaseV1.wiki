CLEAR EVENTS [ALL]<br>


Remarks
Clears the active READ EVENTS, releasing control to the code after the READ EVENTS command.<br>

### Parameters
**ALL**<br>
When ALL is included, all READ EVENTS are cleared.


### Example
>`* Demonstrate CLEAR EVENTS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`aFrm=createobject("form")`<br>
>`aFrm.AddObject("TMR1","timer")`<br>
>`aFrm.TMR1.Enabled=.T.	&& Timer initializes when form is created`<br>
>`aFrm.TMR1.Interval=5000`<br>
>`aFrm.SetMethod("TIMER","CLEAR EVENTS")`<br>
>`aFrm.Show`<br>
>`READ EVENTS`<br>
>`? "Read events cleared`<br>

### Note
JAXBase has no limit on the number of CLEAR EVENTS allowed.
