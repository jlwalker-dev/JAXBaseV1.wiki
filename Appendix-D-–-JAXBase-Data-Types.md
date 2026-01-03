Data types in JAXBase are very similar to normal XBase field types.


### Character
Character data is any character from ASCII value 0 to ASCII value 255, but is typically thought of as strings of letters, numbers, and symbols.  Character data can be appended to other character data to a maximum length of 2,147,483,647 characters.<br><br>

### Date
The Date data type contains a date from 01/01/0001 to 12/31/9999.  While Date data types do contain a time value, it is always set to 00:00:00 (midnight).  Date types do not contain timezone information.

### DateTime
The DateTime data type contains a date from 01/01/0001 to 12/31/9999 with a time value from 00:00:00 (midnight) to 11:59:59.  DateTime types do not contain timezone information.


### Integer
Numeric data type of whole values.  

### Logical
Logical (or boolean) data types have either a true (.T.) or false (.F.) value.


### Numeric
Numeric data types are numbers.  Numbers can be any valid number, but may turn to a scientific notation outside the range -549,755,813,999.9999 to 549,755,813,999.9999 for floating point and -72,057,594,037,927,936 to 72,057,594,037,927,936 for integer.  Exactly where a numeric value converts to scientific notation depends on various factors, which include the operating system.


### Zone Time
Zone time is the same as a DateTime data type, except it's set for a specific time zone (default is GMT).  Use SET ZONETIME to change the default. When a value is assigned, the value is altered to match the zone time of the variable.