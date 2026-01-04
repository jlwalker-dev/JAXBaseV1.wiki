### Math Basics 
Or skip to _Advanced Math_ below<br><br>

<br><br>
### Advanced Math Topics
<br>

**Object Comparison**<br>
JAXBase adds to object comparison as follows:

  * The = operator will return true (.T.) if both objects point to the same instance or if the properties of both objects are exactly the same (except for the properties AError and ClassID)

  * The == operator will only return true (.T.) if both objects point to the same instance.

  * The > operator will return true (.T.) in the case of OBJ1 > OBJ2 if OBJ1 was created after OBJ2, no matter the object types.  Likewise the < operator will return true (.T.) if OJB1 was created before OBJ2, no matter the types.

  * All other operands (>=, <=, $, +, etc.) will raise an error if used with objects.<br><br>

**Date and DateTime Comparison**
JAXBase stores Date and DateTime values as a DateTime string so you can directly compare a Date with a DateTime value and get the correct return value based on the fact that a Date value has the time component set to midnight (00:00:00).<br><br>


**String Comparison**
You can compare a Character type with any other type, since JAXBase will convert the other value to a string before comparison.<br><br>