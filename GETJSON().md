GETJSON(cJSONString,cFieldToReturn)


Status
Slated for Version 0.6

Remarks
Returns a field value from a JSON string.
Parameters
cJSONString
Character expression holding the JSON string to parse.

cFieldToReturn
Character expression holding the name of the JSON field to return.

Example
* DEMONSTRATE GETJSON()
SET TALK OFF
CLEAR
JSONString=[{"Name":"Fred","BDate":1979/07/05,"Balance":140.73,"LastIn":"2025-04-17 13:41:00"}]
Name=JSON(JSONString,"Name")
BirthDate=JSON(JSONString,"Bdate")
Balance=JSON(JSONString,"balance")
LastIn=JSON(JSONString,"lastin")
? VARTYPE(Name),Name
? VARTYPE(BirthDate),BirthDate
? VARTYPE(Balance),Balance
? VARTYPE(LastIn),LastIn


Return Value
Supported JAXBase data type 

 
Note
The JSON will parse a JSON string and return the value of the JASON field from the JSON string.  The data type returned depends on the JSON string, but will one of the following

JSON Conversion |  
-- | --
A | Array containing elements from the JSON field
C | Character
D | Date
L | Logical
N | Numeric (including integer, float, double, etc)
O | Returns an EMPTY object with fields/values of the JSON object
T | DateTime
U | Uknown or invalid field name
X | .NULL.

A JSON array will change the receiving variable into a JAXBase array variable, while a JSON object will change the receiving variable into a JAXBase object variable using the EMPTY class.

See Also
EMPTY Class
PUTJSON() Function
JAXBase Data Types
