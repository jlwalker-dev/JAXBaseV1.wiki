DO FORM cForm [NAME cVar [PRIVATE|LOCAL]] [WITH eParameterList] [TO cVar] [NOSHOW][[APARAMETERS]] Command<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Loads and displays a form.<br><br>

### Parameters
**cForm**<br>
Specifies the name of the form or form set to run. <br>

**NAME cVar [PRIVATE]**<br>
Specifies a variable or array element with which you can reference the form or form set. associated with the form.  The NAME variable is created as a global variable unless PRIVATE is issued.<br>

**WITH eParameterList**<br>
Specifies the parameters passed to the form or form set. If a form set is run, the parameters are passed to the form set's Init method if the form set's WindowType property is set to ModeLess (0) or Modal (1). The parameters are passed to the Load method if the form set's WindowType property is set to Read (2) or ReadModal (3). <br>

**TO cVar**<br>
Specifies a variable to hold a value returned from the form. If the variable doesn't exist, JAXBase automatically creates it. Use the RETURN command in the Unload event procedure of the form to specify the return value. If you do not include a return value, the default value of true (.T.) is returned. If you use TO, the WindowType property of the form must be set to 1 (Modal).  If the form Init event procedure returns .F., preventing the form from being instantiated, the Unload event procedure will not return a value to VarName. <br>

**NOSHOW**
Specifies that the form's Show method isn't called when the form is run. When you include NOSHOW and run the form, the form is not visible until the form's Visible property is set to true (.T.) or the form's Show method is called. <br>

 

### Example
>`* Demonstrate DO FORM`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DO FORM TEST1`<br>
>`RETURN`<br>
>
>`DEFINE CLASS TEST1 AS FORM`<br>
>`	.Caption="Empty Form – Click close icon to exit -->"`<br>
>`	.HEIGHT=200`<br>
>`	.LEFT=100`<br>
>`	.TOP=100`<br>
>`	.WIDTH=300`<br>
>`	.WindowType=1	&& MODAL`<br>
>`ENDDEFINE`<br>


### Note
DO FORM executes the Show method for the form or form set.<br>

If you specify a NAME variable that doesn't exist, JAXBase creates it. If you specify an array element, the array must exist before you issue DO FORM. If the variable or array element you specify already exists, its contents of that element are overwritten. <br>

If you omit the NAME clause, JAXBase creates an object type variable with the same name as the form or form set file. Include PRIVATE to set the scope of the format as a private variable.  The form is released when the variable loses scope.  If you don't include LINKED, the variable is set as a global variable and will stay in memory until the form is closed, the variable is released, or the program ends.<br>

If the form property RELEASEONEXIT=.F. then the form object will not be released when the form is closed.<br>
