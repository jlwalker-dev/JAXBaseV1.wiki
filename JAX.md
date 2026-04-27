The _JAX variable is analogous to the _VFP variable in Visual FoxPro.  It is an application wide variable that provides information about the environment.  The JAX class is used to create the _JAX variable.  You can create a JAX class variable in your program and like the _JAX variable, it will be a read-only object.<br>

<br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | --
ActiveForm | Object | Y | Direct reference to the currently active form
ActiveMonitor | Object | Y | Direct reference to the monitor that contains the upper left corner of the active form
ActiveProject | Object | Y | Direct reference to the currently active project file
Config | Character | Y | Full configuration file name including path
DefaultFolder | Character | Y | Same as   SET("Default") which returns the current default folder
FullName | Character | Y | Full name of the JAXBase IDE or Runtime application including path
Instance | Character | Y | System ID differentiating multiple copies of the same application
PathList | Character | Y | Search path list with paths delimited by semicolons
Screen | Object | Y | Direct reference to the main JAXBase screen
Version | Numeric | Y | Version returned as Major.Minor format (ex: 2.14)
X64 | Logical | Y | True (.T.) indicates running under the 64-bit version
| |
| |
| |
ClassEditor | Character | Y | Location and name of the editor (default is EDIT_VCX.APP)
FileEditor | Character | Y | Location and name of the editor (default is empty string)
FormEditor | Character | Y | Location and name of the editor (default is EDIT_SCX.APP)
ImageEditor | Character | Y | Location and name of the editor (default is EDIT_IMG.APP)
LabelEditor | Character | Y | Location and name of the editor (default is EDIT_LBX.APP)
MenuEditor | Character | Y | Location and name of the editor (default is EDIT_MNX.APP)
ProjectEditor | Character | Y | Location and name of the editor (default is EDIT_PJX.APP)
ProgramEditor | Character | Y | Location and name of the editor (default is empty string which brings up the internal code editor)
ReportEditor | Character | Y | Location and name of the editor (default is EDIT_RPX.APP)
TableEditor | Character | Y | Location and name of the editor (default is EDIT_DBF.APP)

<br>

### Note
A JAX object is read only.  Changes to associated SET commands are reflected immediately.<br>