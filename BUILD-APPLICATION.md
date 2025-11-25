BUILD APPLICATION cProjectName [TO cApplicationName]<br>


### Status
Slated for Version 1.0<br>

### Remarks
Compiles and bundles all files included in a project into an APP which can be run by the JAXRun executable.<br>

### Parameters
**cProjectName**<br>
Literal filename of the project file (PJX) to compile into an application.<br>

**cApplicationName**<br>
If supplied, creates an application using the cApplicationName literal.<br>

### Example
* Create TEST1.APP from Test.pjx
BUILD APPLICATION Test AS Test1


### Note
If any errors are generated, a text file named the same as the application name but with an ERR extension is created.  This will contain the log of the process and list any errors found.<br>

### See Also
[[BUILD EXECUTABLE]] Command<br>
[[BUILD PROJECT]] Command<br>
[[CREATE PROJECT]] Command<br>
