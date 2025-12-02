OBJTOJSON(oObject[,cControl])


Status
Slated for Version 0.6

Remarks
Creates a JSON string of an object's properties.

Parameters
oObject
JAXBase class object

cControl
Character expression providing control to what is saved.

Example
* Demonstrate 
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


Return Value
Character

Note
OBJTOJSON() creates a valid JSON string base on the contents of the object.

The optional cControl parameter is a character string that begins with the word LIKE: or EXCEPT: and is then followed by one or more field name skeletons, separated by commas, indicating whether to include or exclude properties with those names.

See Also
GETJSON()
JSONTOOBJ()
PUTJSON()
