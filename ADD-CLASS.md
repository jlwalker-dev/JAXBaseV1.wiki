ADD CLASS ClassName [OF ClassLibraryName1] to ClassLibraryName2 [OVERWRITE]


### Status
Slated for Version 1.0<br>

### Remarks
Copy a class from one class library to another.<br>

### Parameters
**ClassName**<br>
Name of class to be added to the VCX file.<br>

**OF ClassLibraryName1**<br>
If included, copies the class from the supplied VCX file.<br>

**TO ClassLibraryName2**<br>
VCX file name that will have the class written to it.<br>

**OVERWRITE**<br>
If included, it will overwrite any matching class name.<br>

### Note
Use ADD CLASS to add a class definition to an existing class library or copy from one class library to another.  A class can only be added to a VCX file.<br>

ADD CLASS will work at runtime or in the IDE, but the VCX needs to be compiled before it can be used.<br>

If the class name already exists in ClassLibraryName1 and OVERWRITE is not specified, an error is generated.<br>

If you omit OF ClassLibraryName1, JAXBase will look for ClassName in all open class libraries. If the ClassName is not found, an error is generated.<br>

An error message will be generated if you attempt to write to a class library that already has a class with the same name.<br>

 
### See Also
[[ACLASS()]] Function<br>
[[AMEMBERS()]] Function<br>
[[CREATE CLASS]] Command<br>
[[CREATE CLASSLIB]] Command<br>
[[DEFINE CLASS]] Command<br>
[[MODIFY CLASS]] Command<br>
[[RELEASE CLASSLIB]] Command<br>
[[REMOVE CLASS]] Command<br>
[[RENAME CLASS]] Command<br>
[[SAVE CLASS]] Command<br>
[[SET CLASSLIB]] Command<br>
