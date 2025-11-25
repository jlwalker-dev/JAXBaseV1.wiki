BUILD EXECUTABLE cProjectName [TO cApplicationName] [AS WINDOWS | LINUX]<br>


### Status
Slated for Version 2.0<br>

### Remarks
Compiles and bundles all files included in a project into an executable which can be run natively by the operating system.<br>

### Parameters
**cProjectName**<br>
The name of the project file (PJX) to compile into an application.<br>

**cApplicationName**<br>
Normally, the application file stem is the same as the application file stem, but the TO clause allows you to specify a different application name.<br>

**Windows|Linux**<br>
Specify the type of executable for the desired target operating system.<br>

### Example
>`* Create a Linux executable`<br>
>`BUILD EXECUTABLE Test TO Test1 AS LINUX`

### Note
You can create an EXE for any supported operating system.<br>
If any errors are generated, a text file named the same as the application name but with an ERR extension is created.  This will contain the log of the process and list any errors found.<br>

### See Also
[[BUILD APPLICATION]] Command<br>
[[BUILD PROJECT]] Command<br>
[[CREATE PROJECT]] Command<br>
