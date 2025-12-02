PUTJSON(cJSON,cName,eExpression)<br>


### Remarks
Adds or updates a field name and value to a JSON string.<br>

### Parameters
### cJSON<br>
JSON string to update.<br>

**cName**<br>
Field name to add or update.<br>

**eExpression**<br>
JAXBase expression to place into the JSON string.<br><br>

### Example

	* Demonstrate PUTJSON()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET STRICTDATE TO 0
	ACTIVATE CONSOLE
	CLEAR
	
	cJSON=PUTJSON("","Name","JOHN SMITH")
	cJSON=PUTJSON(cJSON,"BDate",{07/04/1999})
	cJSON=PUTJSON(cJSON,"Balance",114.37)
	
	DIMENSION aTest[3]
	aTest[1]=7
	aTest[2]=14
	aTest[3]=21
	
	cJSON=PUTJSON(cJSON,"Misc",aTest)
	
	? cJSON


### Return Value
Character<br><br>

 
### Note
PUTJSON() will accept an empty string and create a valid JSON string with the property provided.<br>

PUTJSON() can add any JAXBase data type or object, though care must be taken with objects and arrays, otherwise the JSON string can become quite long.<br><br>

### See Also
[[GETJSON()]] Function<br>
[[JSONTOOBJ()]] Function<br>
[[OBJTOJSON()]] Function<br>
[[PUTJSON()]] Function<br>
