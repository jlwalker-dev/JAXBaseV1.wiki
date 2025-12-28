### THIS
THIS refers to the current object.  Use THIS when in an object's method or event to reference that object directly.  Using THIS when not in an object can raise an error, as it will be set to null (.NULL.).<br><br>

**Example**<br>

	DEFINE CLASS Test AS FORM
	
	PROCEDURE INIT
		THIS.NAME="Test Form"
	ENDPROC
	
	ENDDEFINE

<br>

### THISFORM
THISFORM refers to the parent form of a control when in a control's method or event.  If used in the form's method or event, it is equivalent to using THIS.  Using THISFORM when there is no underlying form can raise an error, as it will be set to null (.NULL.).<br><br>

	* Define the Test FORM class
	DEFINE CLASS Test AS FORM
	TBValue=""	

	PROCEDURE INIT
		THISFORM.NAME="Test Form"
	ENDPROC
	
	ADD OBJECT Text1 AS MYTEXT
	ENDDEFINE

	* Define the MYTEXT class
	DEFINE CLASS MYTEXT AS TEXT
	
	PROCEDURE VALID
		IF EMPTY(THIS.VALUE)
		ELSE
			THISFORM.TBValue=ALLTRIM(THIS.VALUE)
		ENDIF
	ENDDEFINE

<br>

### THISFORMSET
THISFORMSET refers to the FORMSET object that binds multiple forms together.  You can access all forms (and their objects) that are linked to the THISFORMSET as shown in the example.  Using THISFORMSET when there is no underlying formset object can raise an error, as it will be set to null (.NULL.).<br><br>

**Example**

	FSet=CREATEOBJECT("FORMSET")
	FSet.ADDOBJECT("FORM","FORMA")
	FSet.ADDOBJECT("FORM","FORMB")
	
	FSet.FORMA.Caption="Form A"
	FSet.FORMB.Caption="Form B"


### See Also
[[FORM]] Class<br>
[[FORMSET]] Class<br>
