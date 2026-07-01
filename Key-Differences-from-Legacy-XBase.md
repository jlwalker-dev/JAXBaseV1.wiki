# JAXBase Departures from XBase
JAXBase is highly object-oriented, and most legacy/MS-DOS commands and last-century paradigms have been removed.<br>
* The @ commands, color pairs, and color schemes no longer exist.<br>
* Menus and related components are now classes instead of commands.<br>
* COLUMNS and other collections common to various classes have now been rolled up into the OBJECTS collection.<br>
<br>
Most JAXBase table commands will be able to interact with a SQL database and its tables.  Additionally, the SQL class provides you with rich features, allowing you to use the specific syntax for your preferred SQL engine.<br>
<br>
JAXBase is designed to be a true cross platform language.  Windows will be the first targeted operating system with Linux support coming in Version 1.  Operating system specific features are not part of the language, but there will be ways to communicate with the operating system using external add-on libraries.<br>
<br>
When the XBase language was introduced, micro-computers had one floppy disk capable of holding under three hundred Kbytes which meant that every byte was precious and thus abbreviated commands were allowed.  Today, clarity is much more important and JAXBase is fairly limited in what it will allow for abbreviations.   If the command can be abbreviated, there will be a section header called Abbreviation which details accepted abbreviations for the command.<br><br>

* Proper spacing with commands is required.  An example of required spacing (where ^ = space)<br>
  INSERT^INTO^Table^(field1,field2)^VALUES^(expr1,expr2)<br>
* Expressions have fewer requirements for proper spacing and require spacing to differntiate objects, varaibles, and operands like AND/OR/NOT from each other.  Spaces are required for _A=B OR C=D_ but not _A=B.OR.C=D_ or _(1+a)*result-pi()_.<br>
<br>
There is no local database container support or compound indexes (CDX) in Version 1. Only simple indexes (IDX) are available for local tables and cursors.<br><br>
Reports and labels are rendered using open-source office suites.<br><br>
JAXBase tables are not backward compatible due to the registered index feature, but JAXBase can read dBase and VFP tables.<br>
<br>
Other differences<br><br>

* Many VFP SYS() commands are supported via SYS.prg<br>
* SQLConnect(), SQLStringConnect(), and other commands are supported using the SQLCommands.prg procedure file.<br>
* Various JAXBase classes have fewer properties than their VFP relatives.  Some of those properties will appear in later versions, but several will likely never be supported.<br>
* Some expected features will not be supported until Version 2.0<br>
* The ? and ?? commands do not print to forms, rather all output is directed to the IDE Screen.<br>
* Legacy xBase allows you to define array subscripts using () or [], but JAXBase requires [] for defining an array subscript.  This provides clarity to your code.<br>
* Entering a numeric expression in a XBase program as a command in a program assumes a GOTO command.  In JAXBase, if a JAX or UDF function is in the expression, it will be executed, but the results returned by expression are discarded.<br>
* Most legacy systems won't allow you to have an object variable A through J because those are work area references.  In the case of B=A.CAPTION, if there is no open matching workarea/field, but there is an object variable named A, then the object variable is referenced.  However, if A was not an object variable, a _Field Not Found_ error is raised.<br>
* Cursor adapters and views are not supported and efforts are being made to make them an obsolete concept.<br>
* DataSource connection strings (e.g. DSN=Name) are not supported in Version 1, only ODBC connection strings.<br>
* In VFP, the Application property of an object is basically the same thing as the _VFP object.  It was decided that it would be redundant to include the Application property, instead use the global _JAX object in place of the _VFP object and Application property.<br>
* Drag and Drop will not be included in Version 1.0, though it may appear in a later 1.x version.  Version 2 will include Drag and Drop capabilities in both Windows and Linux versions.<br>