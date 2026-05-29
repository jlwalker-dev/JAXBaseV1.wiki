GETJSON(cJSONString,cFieldToReturn)

<br>

### Remarks
Returns a field value from a JSON string.<br>

<br>

### Parameters
**cJSONString**<br>
Character expression holding the JSON string to parse.<br>

**cFieldToReturn**<br>
Character expression holding the name of the JSON field to return.<br>

<br>

### Example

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


### Return Value
Supported JAXBase data type <br>

<br>

### Note
The GETJSON function will parse a JSON string and return the value of the JASON field from the JSON string.  The data type returned depends on the JSON string, but will one of the following<br>

Type |  Description
-- | --
A | Array containing elements from the JSON field
C | Character
D | Date
L | Logical
N | Numeric (including integer, float, double, etc)
O | Returns an object with fields/values of the JSON object
T | DateTime
U | Uknown or invalid field type
X | .NULL.

A JSON array will change the receiving variable into a JAXBase array variable, while a JSON object will change the receiving variable into an object.<br>

<br>

### See Also
EMPTY Class
PUTJSON() Function
JAXBase Data Types
