The following table lists the errors returned by JAXBase.  Any error over 9999 is considered an unhandled error.<br><br>

Error | Description
 -- | --
1 | File '{0}' does not exist
2 | Command cannot be called in interactive mode
3 | File '{0}' is in use
4 | End of file encountered
5 | Record is out of range
6 | Too many files open
7 | File '{0}' already exists
8 | Parameter commands must be the first executable statement a the program
9 | Data type mismatch
10 | Syntax error {0}
11 | Function argument value, type, or count is invalid {0}
12 | Variable '{0}' not found
13 | Alias '{0}' not found
15 | '{0}' is not a table
16 | Unrecognized command verb
17 | Table number is invalid
20 | Record is not in index
21 | Length of variable strings exceeds amount of memory
22 | Too many variables
24 | Alias name '{0}' already in use
26 | Table '{0}' has no index order set
27 | Not a numeric expression
31 | Invalid subscript reference
36 | Command contains unrecognized command or keyword
46 | {0} Expression evaluated to an illegal value
52 | No table is open in the current work area
94 | Must specify additional parameters
95 | Must specify at least {0} parameter(s)
<b>100 | <b>------------------------------------------------------------
107 | Operator/operand type mismatch {0}
112 | Invalid key length
<b>200 | <b>------------------------------------------------------------
202 | Invalid path or file name {0}
232 | '{0}' is not an array
233 | '{0}' is already an array
<b>300 | <b>------------------------------------------------------------
333 | Not supported error
334 | IO Exception occured
<b>400 | <b>------------------------------------------------------------
401 | IO Exception
499 | Out of memory
<b>500 | <b>Images
501 | Image {0} already exits in registry
502 | Image {0} not found in registry
503 | Could not delete image {0} from registry
519 | Invalid Image Name {0}
599 | Internal image registry error
<b>1100 | <b>------------------------------------------------------------
1111 | Invalid file descriptor
1112 | Error closing the file
1113 | File is not open
1115 | Invalid operation for a cursor
1195 | Object file '{0}' was compiled in a previous version of JAXBase
1196 | '{0}' is not a JAXBase .EXE file.
<b>1200 | <b>------------------------------------------------------------
1203 | Mismatched SCAN/ENDSCAN command structure
1207 | Mismatched FOR/ENDFOR command structure
1208 | Cannot change scope of variable {0}
1209 | Mismatched DO WHILE/ENDDO command structure
1210 | Mismatched DO/UNTIL command structure
1211 | Mismatched IF/ELSE/ENDIF command structure
1213 | Mismatched DO CASE/CASE/ENDCASE command structure
1229 | Too few arguments
1230 | Too many arguments
1231 | Missing operand
1232 | Missing expression
1234 | Subscript is outside defined range
<b>1300 | <b>------------------------------------------------------------
1300 | Value must be greater than 0
<b>1400 | <b>------------------------------------------------------------
1466 | Connection handle is invalid
1497 | Invalid DSN connection information
1498 | SQL SELECT statement is invalid
1499 | SQL DSN parameter is invalid
<b>1500 | <b>------------------------------------------------------------
1524 | Printer Error: {0}
1525 | Barcode Error: {0}
1526 | Connectivity error: {0}
1527 | ODBC Error: {0}
1533 | The property {0} is read only
1541 | Connection already established
1552 | File '{0}' is not a database
1553 | File '{0}' is a database
1559 | Property '{0}' is not found
1564 | Table '{0}' already exists
1575 | Object name is invalid: {0}
1590 | Already in a transaction
1591 | Mismatched Begin/End Transaction structure
1592 | Rollback: not in a transaction
<b>1600 | <b>------------------------------------------------------------
1601 | Registered index '{0}' is not found
1602 | Registered index '{0}' does not belong to this table
1603 | Registered index '{0}' could not be opened
1604 | Registered index '{0}' does not match the table
1605 | Registered index '{0}' is invalid or corrupted
1662 | Unknown data type '{0}'
1683 | Index tag or file name is not found
<b>1700 | <b>------------------------------------------------------------
1705 | File access is denied
1712 | Field '{0}' is duplicate or invalid
1732 | Data type is invalid for this variable or property
1733 | No definition for class {0} was found
1737 | '{0}' is a method, event, or object
1738 | Property '{0}' is not a method or event
1753 | Event/method '{0}' is already defined
1766 | Object '{0}' is not found
1771 | Method/Event/Property {0} already exists
1777 | Function is not supported on remote tables or views
<b>1800 | <b>------------------------------------------------------------
1800 | SQL: Internal error
1801 | SQL: Connection not established
1802 | SQL: Connection already established
1803 | SQL: Invalid connection string parameter '{0}'
1804 | SQL: Invalid connection string
1805 | SQL: Connection failed
1806 | SQL: Disconnected
1807 | SQL: Not authorized
1808 | SQL: Invalid SQL statement
1809 | SQL: Invalid SQL command
1866 | SQL: Invalid {0} specification
1879 | Missing Primary key
<b>1900 | <b>------------------------------------------------------------
1901 | Object not initialized
1902 | Class {0} failed to initialize
1903 | Invalid child object
1921 | Not an object array
1924 | '{0}' is not an object
1926 | Cannot nest class definitions
1927 | Statement is not allowed in a class definition
1928 | Statement can only be used in a class definition
1939 | WITH/ENDWITH mismatch
1940 | Expression must be inside WITH/ENDWITH structure.
1960 | Illegal redefinition of variable {0}
1963 | Directory {0} does not exist
1992 | {0} is not a function, procedure, or program
1999 | Feature not implemented {0}
<b>2000 | <b>------------------------------------------------------------
2022 | Path or file name was not found {0}
2058 | Mismatched Try/Catch/Finally/Endtry structure
2080 | Cannot open a file when one is in use
2081 | There is no file in use
2082 | Could not open file {0}
2083 | Could not read from file {0}
2084 | Could not write to file {0}
2088 | File {0} is read only
2091 | Table {0} has become corrupted.  The table will need to be repaired before using again
<b>2200 | <b>------------------------------------------------------------
2220 | A negative value is not accepted for this request
2222 | You are not authorized to access {0}
2223 | IO Exception with {0}
2224 | Not supported: '{0}'
2225 | Unsupported media
2226 | Access violation
<b>2300 | <b>------------------------------------------------------------
2300 | WITH stack underflow
2301 | Empty WITH stack
2305 | Unhandled Try/Catch error
<b>2400 | <b>------------------------------------------------------------
2400 | THIS can only be associated with an object
2401 | THISFORM does not point to a form
2402 | THISFORMSET does not point to a formset
2403 | Cannot make {0} a public variable
2404 | Cannot make {0} a private variable
2405 | {0} cannot be overwritten
<b>3000 | <b>Object related errors
3001 | A Form or BrowseWindow named {0} already exists
3002 | The variable {0} is already defined as an object
3003 | Value or index is out of range
3010 | Unexpected opening bracket/parenthesis
3011 | Unexpected closing bracket/paren
3012 | Unexpected variable {0} in an object reference
3013 | Unexpected object reference {0} in statement
3014 | Object {0} already exists
3015 | Objects of type EMPTY must be added as a property
3016 | Cannot add objects to class of type {0}
3017 | No Forms found in Formset {0}
3018 | Not a member of an object
3019 | This class doesn't have an objects array
3020 | Database {0} already exists
3021 | Invalid work area number
3030 | Could not parse ObjectID from database for table {0}
3031 | Failed to retrieve table {0} records from database
3032 | Invalid or corrupt database container {0}
3022 | No table is open in work area {0}
3023 | Property {0} is protected and cannot be read
3024 | Property {0} is protected and cannot be changed
3025 | Object array cannot be updated
3099 | Unhandled exception in class {0}
<b>3100 | <b>------------------------------------------------------------
3100 | Cannot alter an active connection
<b>4000 | <b>------------------------------------------------------------
4001 | Cannot initialize a field object with a null value
4012 | Field {0} not found
4013 | Console {0} not found
4014 | Data session {0} is not active
4015 | Unknown scope reference
<b>6000 | <b>SQL/ODBC error translation
6000 | Invalid connection string
6001 | SQL Disconnected
6002 | Not autorized
6003 | Invalid or unknown SQL connection property {0}
6004 | SQL connection is not initialized
6005 | Must select SQL Engine type
6006 | The SQL engine returned a null response
6007 | The SQL engine returned unexpected results
<b>6100 | <b>------------------------------------------------------------
6100 | Invalid SQL data type {0}
6101 | SQL data type not supported for this operation {0}
6200 | SQL command execution error: {0}
6201 | SQL command preparation error: {0}
6202 | SQL parameter binding error: {0}
6203 | SQL column binding error: {0}
6204 | SQL transaction error: {0}
6205 | SQL cursor error: {0}
6300 | SQL data retrieval error: {0}
6301 | SQL data update error: {0}
6302 | SQL data insertion error: {0}
6303 | SQL data deletion error: {0}
<b>7000 | <b>7000 - 7999 are reserved for user created errors
<b>8000 | <b>------------------------------------------------------------
8000 | Invalid Form Table definition - {0}
8001 | Compiled code is corrupted in {0}
8002 | Duplicate procedure name found in {0}
8003 | File Header is invalid for {0}
<b>9000 | <b>------------------------------------------------------------
9000 | ERROR: {0}
9001 | User/Password combination does not match
9002 | The four character registration code is missing for key generation
<b>9100 | <b>------------------------------------------------------------
9100 | Invalid or unknown command {0}
9101 | Invalid command parameter(s)
9102 | Invalid or missing file name or expression
9203 | Invalid or unknown device type
<b>9300 | <b>------------------------------------------------------------
9300 | System Error - expressions cannot be sent by reference
<b>9600 | <b>------------------------------------------------------------
9666 | xBase language function or command not implemented: {0}
<b>9900 | <b>System Errors
9900 | JAXBase Class error - check the class AError array for more information
9987 | Macro expansion error
9988 | System Math: Stack overflow
9989 | System Math: Stack underflow
9990 | System error - check system debug log for more information
9992 | Bad or corrupted object code
9993 | Bad or corrupted executable code
9994 | Unknown JAX Command {0}
9995 | Unhandled runtime exception in JAXMath system: {0}
9996 | Internal consistency error: {0}
9997 | Error compiling source for {0}
9998 | Fatal runtime exception: {0}
9999 | System Error: {0}
