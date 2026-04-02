The _JAX environment variable provides current information of the JAXBase system.<br>


Property | Data Type | Description
-- | -- | --
ActiveForm | Object | Direct reference to the currently active form
ActiveProject | Object | Direct reference to the currently active project file
Config | Character | Configuration file name and path
DefaultFolder | Character | Same as   SET("Default") – returns current default folder
FullName | Character | Path and name of the JAXBase IDE or Runtime application
Instance | Character | SYSID value differentiating multiple copies of the same application
PathList | Character | Search paths   delimited by semicolons
Screen | Object | Direct reference to the main JAXBase screen
Version | Numeric | Version is returned in Major.Minor format (ex: 2.14)
X64 | Logical | .T. indicates running under the 64-bit version
| |
| |
| |
ClassEditor | Character | Location and name of the editor (default is EDIT_VCX.APP)
FileEditor | Character | Location and name of the editor (default is empty string)
FormEditor | Character | Location and name of the editor (default is EDIT_SCX.APP)
ImageEditor | Character | Location and name of the editor (default is EDIT_IMG.APP)
LabelEditor | Character | Location and name of the editor (default is EDIT_LBX.APP)
MenuEditor | Character | Location and name of the editor (default is EDIT_MNX.APP)
ProjectEditor | Character | Location and name of the editor (default is EDIT_PJX.APP)
ProgramEditor | Character | Location and name of the editor (default is empty string)
ReportEditor | Character | Location and name of the editor (default is EDIT_RPX.APP)
TableEditor | Character | Location and name of the editor (default is EDIT_DBF.APP)

<br>

### Note
The _JAX environment object is read only.  Changes can be made via SET commands.<br>
