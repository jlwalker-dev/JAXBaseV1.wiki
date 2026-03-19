### This is an early prototype of using threads in JAXBase
_More information will be posted here prior to the release of Version 1.0_

**Threads**<br>

	oThread1=THREAD()
	oThread1.WriteMethod("Invoke","DO ThreadInvoke with this")
	
	DO cPrgName [WITH eParameter1 [, eParameter2 [,...]] IN oThread1
	
	...
	
	
	PROCEDURE ThreadInvoke
	LPARAMETER oThread
	LOCAL request
	
	IF VARTYPE(oThread)="O" AND LOWER(oThread.BaseClass)=="thread"
	    IF oThread.Active
	        request=oThread.Request()
	        <commands to process the request>
	    ENDIF
	ENDIF
	
	RETURN

