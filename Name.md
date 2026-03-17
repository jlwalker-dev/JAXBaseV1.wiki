The Name property is used to distinguish controls by name.  While JAXBase uses the ClassID as a unique marker, the name must also be unique for all controls on a given visual container.  If you have a form with a textbox and a container that also has a textbox, you can name them both the same because their paths are different.<br>

As an example, let the form be named FORM1, the container be named CONTAINER1, and both text boxes are named TEXT1.  To address each would be as follows:<br>

Text box on the form: _FORM1.TEXT1_<br>
Text box in the container: _FORM1.CONTAINER1.TEXT1_<br>

<br>

All visual controls support the Left property including:<br>
[[Barcode]], [[Checkbox]], [[ComboBox]], [[Column]], [[CommandButton]], [[CommandGroup]], [[Container]], [[EditBox]], [[Form]], [[Grid]], [[Image]], [[Label]], [[Line]], [[ListBox]], [[Menu]], [[MenuItem]], [[OptionButton]], [[OptionGroup]], [[PageFrame]], [[Shape]], [[Spinner]], [[TextBox]], [[ToolBar]], [[ToolButton]], [[Video]]<br>

Most non-visual classes support the AddProperty method including:
[[AI]], [[Collection]], [[Custom]], [[File]], [[Formset]], [[FTP]], [[HTTP]], [[IPC]], [[IRC]], [[PGP]], [[Pipe]], [[POP3]], [[Printer]], [[SMS]], [[SMTP]], [[Sound]], [[SQL]], [[TCP]], [[Timer]], [[UDP]]<br><br>

### See Also
[[Class Reference]]