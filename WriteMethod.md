WRITEMETHOD(cMethodName,cSource,lCreate)

<br>

### Remarks
The WriteMethod method is used to write new source code to a method of a class.<br>

<br>

### Properties
**cMethodName**<br>
Character expression of method name to write.<br>

**cSource**<br>
Character expression of source code that will be written to the method<br>

**lCreate**<br>
Logical expression.  When set to true (.T.), if the method does not exist, it will be created.  Otherwise the source is overwritten.<br>

<br>

### Notes
Most JAXBase classes support WriteMethod. Unlike some XBase systems, JAXBase allows you to overwrite a method with new source code at any point.<br>

**WARNING:** Overwriting a method while it is executing may cause unpredictable results.<br>

Visual Classes supporting WriteMethod include:<br>
[[Barcode]], [[Checkbox]], [[Column]], [[ComboBox]], [[CommandButton]], [[CommandGroup]], [[Container]], [[EditBox]], [[Form]], [[FormSet]], [[Grid]], [[Image]], [[Label]], [[Line]], [[ListBox]], [[Menu]], [[MenuItem]], [[OptionButton]], [[OptionGroup]], [[Page]], [[PageFrame]], [[Shape]], [[Spinner]], [[TextBox]], [[ToolBar]], [[ToolButton]], [[Video]]<br><br>

Non-visual classes supporing the AddProperty method include:
[[AI]], [[Collection]], [[Custom]], [[File]], [[Formset]], [[FTP]], [[HTTP]], [[IPC]], [[IRC]], [[PGP]], [[Pipe]], [[POP3]], [[Printer]], [[SMS]], [[SMTP]], [[Sound]], [[SQL]], [[TCP]], [[Timer]], [[UDP]]<br><br>

### See Also
[[Class Reference]]