JSONTOOBJ(cJSON)<br>

### Remarks
Creates a JAXBase EMPTY class object with properties specified in the JSON string.<br><br>

### Parameters
**cJSON**<br>
Valid JSON character expression.<br><br>

### Example

	* Demonstrate JSONTOOBJ
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	JSONString=[{"Name":"Fred","BDate":1979/07/05,"Balance":140.73,"LastIn":"2025-04-17 13:41:00"}]

	oTest=JSONTOOBJ(JSONString)

	DISPLAY MEMORY LIKE oTest


### Return Value
JAXBase EMPTY Class object<br><br>

### Note
An invalid JSON string will cause an error to be generated.<br>

The object will have property types based on the JSON string of type Array, Character, Date, DateTime, Logical, and Numeric.<br><br>

### See Also
[[GETJSON()]] Function<br>
[[OBJTOJSON()]] Function<br>
[[PUTJSON()]] Function<br>
