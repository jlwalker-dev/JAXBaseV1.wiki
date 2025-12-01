FDATE(cFileName)


Status
Slated for Version 0.6

Remarks
Returns the last modified DateTime of the specified file.

Parameters
cFileName
A character expression indicating the name of a file.

Example
* Demonstrate FDATE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FDATE(_JAXFolder+"data\counties.dbf")


Return Value
Numeric

Note
FDATE() returns the last modified date of a file.  If a Fully Qualified File Name (FQFN) is not given, then JAXBase will search for the file in the default path list.  If the file is not found then an error is generated.

See Also
DATETIME() Fucntion
FTIME() Function
LUPDATE() Fuction
FULLPATH() Function
SET PATH Command
