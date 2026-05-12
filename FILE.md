### Remarks
The FILE class replaces the low-level file commands found in many xBase dialects and provides easier code maintenance.  The class handles most errors and simplifies the process of text and binary file manipulation.<br>


### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | --
AError | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
Attributes | Character    | Y | The following file attributes are provided by JAXBase when a file is opened.<br>&nbsp;&nbsp;&nbsp;RO – Read Only<br>&nbsp;&nbsp;&nbsp;WO – Write Only<br>&nbsp;&nbsp;&nbsp;RW – Read & Write<br>&nbsp;&nbsp;&nbsp;B – Opened as binary file<br>&nbsp;&nbsp;&nbsp;T – Opened as text file <br>RO, WO, and RW are mutually exclusive
BaseClass | Character  | Y | FILE
Binary | Logical |  | If .T. then the file is read from and written to at the byte level while .F. reads and    writes text lines terminated by the EOL character(s).
Class | Character |  | Name of this    class
ClassID | Character    | Y | JAXBase object    ID assigned at initialization
ClassLibrary | Character    | Y | Indicates if the    class is part of a class library
Comment | Character |  | Holds user    supplied information
CurrentPosition | Numeric | Y | **Binary Files**<br>Current byte position in file.  Text file returns -1.<br><br>**Text Files**<br>Returns next    line to be read.
EOF | Logical |  | End of file flag
Name | Character |  | Name of form
Parent | Object    | Y | Object to which    the form is attached
ParentClass | Character | Y | Class of parent    object
Tag | Character |  | Holds user    supplied information
FileName | Character | |  Name of file to    open (including path).  If path is not included, JAXBase will attempt to find it in the search path.  Upon successful open, the property will    hold the fully qualified name.
Position | Numeric |  | **Binary Files**<br>Set to -1 if you wish to write to the end of the file<br>Set to 0 or higher start reading or writing at a specific byte location.<br><br>**Text Files**<br>Line to read from next.



### Methods

Method | Description
-- | --
Close | Closes the file    connection
Length | Returns the current    byte count of the file.
Goto | Goto(nPos \|    "TOP" \| "BOTTOM") – sets the CurrentPosition to the    numeric value or 0 if "TOP" is sent, or the last position in the    file if "BOTTOM" is sent.
Open | Open(nAttributes) opens the file    and creates a file connection.  The    value of nAttributes are:<br>Value (additive)        Description<br>1                  Create a new file, delete if it already exists<br>2                  Open for reading<br>4                  Open for writing<br>8                  Open for      binary handling<br><br>Examples:<br>15 - create new file for read/write using binary handling<br>6 – open existing file for read/write
Read | **Binary File**<br>Read(nBytes) used for reading a specified number of bytes from a binary file.    If the end of file is encountered, the EOF flag is set to .T.<br>ReadCount is  updated with the number of bytes read.<br><br>**Text File**<br>Read(nLines) used to read the next nLines from a text file.    If the end of file is encountered, the EOF flag is set to .T.<br>ReadCount is updated with the number of lines read.
Write | **Binary Files**<br>Write(cString    [,nPosition]) writes the number of bytes in cString starting at the value  in the property Position, or if nPosition is provided, at that byte location.    After a successful write, Position (if 0 or greater) is updated to the current position.<br>CurrentPosition property is set to the next byte location after the write complestes.<br>WriteCount is updated with the number of bytes written.<br><br>**Text Files**<br>Write(cString) always appends the string at the end of the file.<br>CurrentPosition is set to -1.<br>WriteCount is    updated with the number of lines written.




### Events

Event | Description
-- | --
Closed | Executed when    the file is successfully closed
Destroy | Executed before    the class is released from memory
Error | Error handler    for this class
Init | Initialization    event
Opened | Executes after a    file is successfully opened


### Notes
Attempting to read past the end of the file when the EOF flag is set to true (.T.) will return an empty result, add an error to the AError array, and set the ReadCount property to 0.<br>

When writing to a binary file, if the value of Position is greater than the length of the file, the file is extended before the string is written.<br>

The File class deals with ASCII strings containing the character values ranging from 0 to 255.  Double byte strings will be supported in Version 2.<br>

The FileName, Name, and Binary properties are read-only while the file is open.<br>

With a file opened for binary handling, if the Position property is set to -1, the file is read from or written to at the current position pointer, which is reflected by the CurrentPosition property.  Otherwise, the value of Position is used to set the position of the next read/write operation.<br>

The CurrentPosition property is updated after a Read or Write operation.  When dealing with a binary file, the Position and CurrentPosition refers to a byte location in the file.  When set for text handling, it refers to the line in the file.<br>

The Position pointer is ignored if the file is opened for text handling.<br>

When a file is opened for binary handling and a read or write operation occurs.  The CurrentPosition is updated.  If the Position property is set to 0 or greater, it is also set to the new current byte position.  <br>

When a file is opened for text handling with ReadWrite attribute, JAXBase attempts to provide an accurate next record to read from value in the CurrentPosition property.  However, when a write operation occurs, the CurrentPosition property is set to -1.  Entering 0 in Position resets the read pointer to the top of the file.  If any other value is entered, the file is traversed until the CurrentPosition-1 record is read.  If the number of lines is less than the Position value, the CurrentPosition will contain the number of lines in the file.<br>

The GOTO() method will also accept the strings "TOP", "BOTTOM", or "BOT" and is not case sensitive.  The CurrentPosition property is updated with the results.  When successful, it will set the Position property to -1.<br><br>


### See Also
[[DELETE FILE]] Command<br>
[[RENAME]] Command<br>
[[ADIR()]] Function<br>
[[Class Reference]]<br>