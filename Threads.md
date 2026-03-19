### This is an early prototype of using threads in JAXBase
_More information will be posted here prior to the release of Version 1.0_

**Threads**<br>

	* Start as a background thread (1=Foreground/Standalone thread)
	* Background threads automatically terminate when JAXBase terminates
	oThread1=THREAD(0)  
	
	oThread1.WriteMethod("Invoke","DO ThreadInvoke with this")
	
	DO cPrgName [WITH eParameter1 [, eParameter2 [,...]] THREAD oThread1
	
	...
	
	* You can make a single thread handler or assign each
	* INVOKE event with it's own handler
	PROCEDURE ThreadInvoke
	LPARAMETER oThread
	LOCAL request
	
	IF VARTYPE(oThread)="O" AND LOWER(oThread.BaseClass)=="thread"
	    * This example will only process the request if the
	    * thread State value is set as Running (State=0)
	    IF oThread.State=0
	        request=oThread.Request()
	        <commands to process the request>
	    ENDIF
	ENDIF
	
	RETURN

