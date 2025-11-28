The _JAX environment variable provides current information of the JAXBase system.<br>


Property | Data Type | Description
-- | -- | --
Path | Character | Path where   this application is located
Version | Numeric | Version is   returned in Major.Minor format (ex: 2.14)
X64 | Logical | .T. indicates   the 64-bit version
Config | Character | Configuration   file name
Instance | Character | SYSID value differentiating   multiple copies of the same application
DefaultFolder | Character | Same as   SET("Default") – returns current default folder
PathList | Character | Search paths   delimited by semicolons
ProjectEditor | Character | Location and   name of the editor (default is EDIT_PJX.APP)
ProgramEditor | Character | Location and   name of the editor (default is empty string)
TableEditor | Character | Location and   name of the editor (default is EDIT_DBF.APP)
FileEditor | Character | Location and   name of the editor (default is empty string)
ImageEditor | Character | Location and   name of the editor (default is EDIT_IMG.APP)
ClassEditor | Character | Location and   name of the editor (default is EDIT_VCX.APP)
FormEditor | Character | Location and   name of the editor (default is EDIT_SCX.APP)
MenuEditor | Character | Location and   name of the editor (default is EDIT_MNX.APP)
ReportEditor | Character | Location and   name of the editor (default is EDIT_RPX.APP)
LabelEditor | Character | Location and   name of the editor (default is EDIT_LBX.APP)

### Note
The _JAX environment object is read only.  Changes can be made via SET commands.<br>

Do not use the instance value by itself to differentiate between copies of the same application.  While unlikely, it is possible for two applications to have the same Instance property value. <br>
