JSONTOOBJ(cJSON)


Status
Slated for Version 0.8

Remarks
Creates a JAXBase EMPTY class object with properties specified in the JSON string.

Parameters
cJSON
Valid JSON character expression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

JSONString=[{"Name":"Fred","BDate":1979/07/05,"Balance":140.73,"LastIn":"2025-04-17 13:41:00"}]

oTest=JSONTOOBJ(JSONString)

DISPLAY MEMORY LIKE oTest


Return Value
JAXBase EMPTY Class object

Note
An invalid JSON string will cause an error to be generated.

The object will have property types based on the JSON string of type Array, Charcter, Date, DateTime, Logical, and Numeric.

See Also
GETJSON() Function
OBJTOJSON() Function
PUTJSON() Function
