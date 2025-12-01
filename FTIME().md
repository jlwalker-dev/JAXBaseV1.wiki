FTIME(cFileName)



Status
Slated for Version 0.6

Remarks
Returns the last modified date of the specified file.

Parameters
cFileName
Character expression holding the file name to get the last modified date.

Example
* Demonstrate FTIME()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FTIME(_JAXFolder+"data\counties.dbf")


Return Value
Character

Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.  If found, it will return the last modified time.  If not, it will return an empty character string.

See Also
FDATE() Function
SET PATH Command
TOSEC() Function
TOTIME() Function
