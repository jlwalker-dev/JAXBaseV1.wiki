# JAXBase Departures from XBase
JAXBase is highly object-oriented, and most legacy/MS-DOS commands and last-century paradigms have been removed.<br>
* The @ commands, color pairs, and color schemes no longer exist.<br>
* ON ERROR is gone.  Use TRY/CATCH/FINALLY or the Error method in classes.<br>
* Menus and its related components are now a class instead of commands.<br>
* COLUMNS and other collections common to various classes have now been rolled up into the OBJECTS collection.<br>
* Most JAXBase table commands will be able to interact with a SQL database and its tables.  Additionally, the SQL class provides you with rich features, allowing you to use the specific syntax for your preferred SQL engine.<br>
* JAXBase is designed to be a true cross platform language.  Windows will be the first targeted operating system with Linux support coming in Version 1.  Operating system specific features are not part of the language, but there will be ways to communicate with the operating system using external add-on libraries.<br>
* When the XBase language was introduced, micro-computers had one floppy disk capable of holding under three hundred Kbytes which meant that every byte was precious and thus abbreviated commands were allowed.  Today, clarity is much more important and JAXBase is fairly limited in what it will allow for abbreviations.   If the command can be abbreviated, there will be a section header called Abbreviation which details accepted abbreviations for the command.<br>
* Proper spacing with commands is required.  An example of required spacing (where ^ = space)<br>
INSERT^INTO^Table^(field1,field2)^VALUES^(expr1,expr2)<br>
* Expressions have fewer requirements for proper spacing since A=B.OR.C=D is easily parsed by a computer.<br>
* There is no local database container support.  <br>
* Only simple indexes (IDX) are available for local tables and cursors.<br>
* Reports and labels are rendered using open-source office suites.<br>
