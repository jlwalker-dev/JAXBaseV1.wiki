PUTJSON(cJSON,cName,eExpression)


Status
Slated for Version 0.6

Remarks
Adds or updates a field name and value to a JSON string.

Parameters
cJSON
JSON string to update.

cName
Field name to add or update.

eExpression
JAXBase expression to place into the JSON string.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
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


Return Value
Character

 
Note
PUTJSON() will accept an empty string and create a valid JSON string with the property provided.

PUTJSON() can add any JAXBase data type or object, though care must be taken with objects and arrays, otherwise the JSON string can become quite long.

See Also
GETJSON()
JSONTOOBJ()
OBJTOJSON()
PUTJSON()
