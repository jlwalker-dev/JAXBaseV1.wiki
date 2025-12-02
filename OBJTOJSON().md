OBJTOJSON(oObject[,cControl])<br>


### Remarks
Creates a JSON string of an object's properties.<br><br>

### Parameters
**oObject**<br>
JAXBase class object<br>

**cControl**<br>
Character expression, providing control to what is saved.<br>

### Example

	* Demonstrate OBJTOJSON()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	SCATTER NAME oRow
	
	? OBJTOJSON(oRow)
	
	? OBJTOJSON(oRow,"LIKE:name,stat*")
	
	? OBJTOJSON(oROW,"EXCEPT:name,stat*")


### Return Value
Character<br><br>

### Note
OBJTOJSON() creates a valid JSON string base on the contents of the object.<br>

The optional cControl parameter is a character string that begins with the word LIKE: or EXCEPT: and is then followed by one or more field name skeletons, separated by commas, indicating whether to include or exclude properties with those names.<br><br>

### See Also
[[GETJSON()]] Function<br>
[[JSONTOOBJ()]] Function<br>
[[PUTJSON()]] Function<br>
