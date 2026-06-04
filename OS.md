The _OS environmental object contains information on the operating system.

Name | Type | Read Only | Description
 -- | -- | -- | --
Distro | Character | Y | Windows - MICROSOFT<br>Linux - DEBIAN, FEDORA, UBUNTU, etc.
GUI | Logical | Y | True (.T.) indicates that JAXBase is running in a Graphical User Interface
GUI_Name | Character | Y | Graphical Desktop Name<br>Windows - WINDOWS<br>Linux - GNOME, KDE, PIXEL, etc.
GUI_Version | Numeric | Y | Graphical Desktop Version
OS | Character | Y | WINDOWS, LINUX, BSD, ANDROID, etc
Version | Numeric | Y | The version number of the current OS (such as 20.04 for Linux)

