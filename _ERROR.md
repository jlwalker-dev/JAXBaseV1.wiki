Remarks
The _ERROR object provides a unified error messaging system for returning error information.  Many objects will have an AERROR array that provides information on all errors that occurred during the last transaction.  <br><br>

### Properties

Property | Data Type | Attributes | Default | Description
-- | -- | -- | -- | --
BaseClass | Character | P | CUSTOM | JAXBase class    this control inherits from
Class | Character | P | _ERROR | Name of the    class control is based upon
ClassID | Character | P |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the    class is part of a class library
ErrorNo | Numeric | R | 0 | JAXBase Error    Number
LineNo | Numeric | R | 0 | Line number    where error occurred – 0 if not relevant
Message | Character | P |   | First message    line from Messages
Messages | Character | R |   | Message text    with all messages terminated with 0x0D
Procedure | Character | R |   | Procedure where    error occurred
RefObject | Object | R | .NULL. | Pointer to    object that is in error
RefObjectError | Numeric | R | 0 | Error number    returned by driver (ODBC, network, etc)

<br>

### Events

Event | Description
-- | --
INIT | Sets the    properties from the parameters passed in
ERROR | If an error    occurs, the error is written to the log, if it is enabled, and a JAXBase    error will be generated.


### Example

	* This is a model of how the ERROR event works in JAXBase objects
	PROCEDURE Error
	LPARAMETERS nErrNo, nErrLine, cMsg, cProcedure, oObj, nObjErrNo
	LOCAL Idx
	
	IF This.AError[1].ErrNo>0
		* Add to the error array
		Idx= alen(this.AError,1)+1
		DIMENSION This.AError[idx]
	ELSE
		* Fill in the first element
		Idx=1
	ENDIF
	
	* Create the _ERROR object and assign it to the array
	This.AError[idx]=CREATEOBJECT("_Error")
	
	WITH This.AError[idx]
		.ErrorNo=iif(vartype(nErrNo)="N",nErrNo,9999)
		.LineNo=iif(vartype(nErrLine)="N",nErrLine,0)
		.Message=iif(vartype(cMsg)="C",cMsg,"")
		.RefObject=iif(vartype(oObj)="O",oObj,null)
		.RefObjectError=iif(vartype(nObjErrNo)="N",nObjErrNo,0)
		.Procedure=iif(varType(cProcedure)="C",cProcedure,"")
	ENDWITH
	
	RETURN


### Notes
You are encouraged to implement _ERROR object arrays when creating your custom error handlers to create a uniform method for error handling.<br>

_ERROR object properties are assigned during initialization and cannot be altered after initialization.<br>

The AERROR array will always have at least one element. If no error occurred, then AERROR[1].ErrorNo will equal zero.<br>

### See Also
[[Program()]] Function<br>
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>
[[Error Method]]<br>
[[Error Handling]]<br>
[[Class Reference]]<br>
