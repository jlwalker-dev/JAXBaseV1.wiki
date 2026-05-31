The object is used to create the [[_JAX]] variable which is analogous to the _VFP variable in Visual FoxPro.

<br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | --
ActiveForm | Object | Y | Direct reference to the currently active form
ActiveMonitor | Object | Y | Direct reference to the monitor that contains the upper left corner of the active form
ActiveProject | Object | Y | Direct reference to the currently active project file
ClassID | Character | Y | System ID differentiating multiple copies of the same application
Config | Character | Y | Full configuration file name including path
DefaultFolder | Character | Y | Same as SET("Default") which returns the current default folder
FullName | Character | Y | Full name of the JAXBase IDE or Runtime application including path
HomeFolder | Character | Y | Folder containing the JAXBase IDE or runtime executable
PathList | Character | Y | Search path list with paths delimited by semicolons
TempFolder | Character | Y | Location of the temp folder
ToolFolder | Character | Y | JAX Tools folder
Version | Numeric | Y | Version returned as Major.Minor format (ex: 2.14)
WorkFolder| Character | Y | Location of the work folder
X64 | Logical | Y | True (.T.) indicates running under the 64-bit version
| |
| |
**Editor references** | | | The default folder is ToolFolder 
BlobEditor | Character | | Location and name of the editor (default is EDIT_HEX.APP)
ClassEditor | Character |  | Location and name of the editor (default is EDIT_CLX.APP)
FileEditor | Character |  | Location and name of the editor (default is empty string)
FormEditor | Character |  | Location and name of the editor (default is EDIT_SCX.APP)
GeneralEidotr | Character | | Loaction and name of the editor (default is EDIT_GEN.APP)
ImageEditor | Character |  | Location and name of the editor (default is EDIT_IMG.APP)
LabelEditor | Character |  | Location and name of the editor (default is EDIT_LBX.APP)
LibraryEditor | Character | | Location and name of the editor (default is EDIT_VCX.APP)
MenuEditor | Character |  | Location and name of the editor (default is EDIT_MNX.APP)
ProjectEditor | Character |  | Location and name of the editor (default is EDIT_PJX.APP)
ProgramEditor | Character |  | Location and name of the editor (default is empty string which brings up the internal code editor)
QueryEditor | Character | | Location and name of the editor (default is EDIT_QRP.APP)
ReportEditor | Character |  | Location and name of the editor (default is EDIT_RPX.APP)
TableEditor | Character |  | Location and name of the editor (default is EDIT_DBF.APP)

<br>

### Note
Except for the editor references, a JAX object is read only.  All properties reflect the current state of the application.<br>

Reminder: SET commands reflect the current state in the current [[datasession]].

Creating a JAX class via code will provide information on the environment, but the editor references will be blank.  Altering them will not affect the JAXBase environment.<br>