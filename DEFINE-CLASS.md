DEFINE CLASS ClassName1 AS ParentClass<br>
&nbsp;&nbsp;&nbsp;&nbsp;[[PROTECTED | HIDDEN] PropertyName1, PropertyName2 ...]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[[.]Object.]PropertyName = eExpression ...]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[ADD OBJECT [PROTECTED] ObjectName AS ClassName2 [NOINIT] [WITH cPropertylist]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[[PROTECTED | HIDDEN] FUNCTION | PROCEDURE Name[_ACCESS |_ASSIGN] [(cParamName | cArrayName[])] <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cStatements<br>
&nbsp;&nbsp;&nbsp;&nbsp;[ENDFUNC | ENDPROC]<br>
ENDDEFINE<br>


### Status
Slated for Version 1.0

### Remarks
Define a class using JAXBase source code instead of the class editor.

### Abbreviation
DEF

### Example
>`* Program: LoadForm.prg`<br>
>`thisForm = CREATEOBJECT("MyForm")`<br>
>`thisForm.show()`<br>
>
>`DEFINE CLASS MyForm AS FORM`<br>
>`	Height=600`<br>
>`	Width=800`<br>
>`	Caption="My First Form"`<br>
>`WindowType=1	// Modal`<br>
>
>`ADD OBJECT btnOK AS Button with caption="\<OK",left=700,top=640`<br>
>`btnOK.ADDCODE(“click”)="wait window this.name timeout 5"`<br>
>`ENDDEFINE`<br>


 
### Note
The order of precedence for loading a user defined class definition is:<br>
DEFINE CLASS definitions in current PRG<br>
Class libraries opened using SET CLASSLIB command<br>
DEFINE CLASS definitions in modules opened with SET PROCEDURE<br>
DEF file where the stem of file name is same as the class name<br>

You can use the JAXBase ADDCODE("method/event name") method to assign a method or event with JAXBase source code.  The code is compiled and then placed into the method or event during runtime and will be executed the next time that method or event is called.  If code already exists in that method or event, an error will be raised.<br>

When loaded, a class definition is put into a cache and executed when the class is referenced, creating an object as defined.  The CREATEOBJECT command is used to convert the class definition into an object.<br>

ClassDemo.prg in the SAMPLES folder shows how to define and use classes.<br>


### See Also
[[ADD]] Command<br>
[[CREATEOBJECT()]] Function<br>
