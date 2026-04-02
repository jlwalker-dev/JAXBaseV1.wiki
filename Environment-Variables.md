### _JAX
Similar to the _VFP object, provides access to certain parts of the runtime system.<br><br>

### _JAXFolder
The system folder that contains the TOOLS, GRAPHICS, EXAMPLES, and other folders that are useful for developing solutions.  This variable is read-only and is set up during installation.  It can only be changed by running the installer again and installing the system folder to a new location.<br><br>

### _JAXHome
This points to the folder where the JAXBase system resides.  Specifically, the IDE, runtime, and help files.  These files should not be altered, but you may need to alter or append the configuration files stored here. This variable is read-only and set at startup.<br><br>

### _JAXTemp
This points to the JAXBase temporary folder, which on Windows is normally C:\PROGRAMDATA\JAXBase\Temp.  This variable is read-only and can be altered by changing the STARTUP.JBI file.  Care should be taken when altering JBI files as it can cause unexpected issues if something is set incorrectly.<br><br>
