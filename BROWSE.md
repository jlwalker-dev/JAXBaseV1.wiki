BROWSE [FIELDS FieldList] [TITLE cTitleText] [NAME cName] [Scope] [FOR lExpr] [NOSHOW] [NOWAIT] [NOAPPEND] [NODELETE]

**NOTE:** Since .NET WinForm grids are difficult and lacking in many ways, BROWSE has some limitations as follows:
* JAXBase must load all records into memory, which limits how large of a table or cursor you can view without causing unacceptable delays or using large amounts of memory.

* Only basic editing and validation are available before version 1.

* Without scroll bars, WinForm grids will not allow you to see all columns if they extend past the viewing area.

* Browse will not pick up a change in the table after it is loaded


<br><br><br>

### Status
Slated for Version 1<br>

### Abbreviation
BROW<br>

### Remarks
JAXBase has a BrowseWindow class that is used to create a browse-window and can be manipulated like other objects.<br>

### PARAMETERS
**FIELDS FieldList**<br>
An optional list of fields to display in the browse window.<br>

**TITLE cTitleText**<br>
Optional text to place into the caption of the browse window.<br>

**NAME cName**<br>
If declared, creates a public variable that holds the browse window object allowing the browse window class to be addressed.<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr**<br>
Logical expression used to filter what records are used.<br>

**NOSHOW**<br>
Prevents the browser window from becoming visible and sets the AUTOONEXIT to false (.F.) so that the browser window stays in memory as long as the variable remains in scope.  If a NAME was not specified, the NOSHOW clause is ignored.<br>


**NOWAIT**<br>
The NOWAIT clause will continue execution after the browser windows is displayed.  The NOWAIT clause is meaningless if the NOSHOW clause is also used.<br>


**NOAPPEND**<br>
Prevents the user from appending to the table or cursor.<br>

**NODELETE**<br>
Prevents the user from marking records for deletion.<br>


### Example
A browse-window can be modified in code by affecting its properties as a JAXBrowseWindow object. <br>

>`BROWSE NAME MyBrowser NOSHOW	&& Create the MyBrowser object with Visible=.F.`<br>
><br>
>`MyBrowser.Columns[1].Header1="Name"`<br>
>`MyBrowser.Columns[1].Width=150`<br>
>`MyBrowser.Columns[2].Header1="Address"`<br>
>`MyBrowser.Columns[2].Width=150`<br>
>`MyBrowser.Height=100`<br>
>`MyBrowser.Width=250`<br>
>`MyBrowser.ReadOnly=.T.`<br>
>`MyBrowser.Show`<br>


### Notes
Omitting the NAME clause creates a private variable using the browser's default name BrowseWindowX, where X is 1 and is incremented until a free name is found.  When the private variable goes out of scope, the browser window will be removed from memory.  Using the NAME clause creates a public variable, allowing the browser to remain in memory until released or overwritten.<br>

When the user hits ESCape or otherwise closes a browse window created with a BROWSE command, it automatically unloads from memory.  The NAME parameter creates a private variable of that name (unless it already exists in which case it makes that variable a BrowseWindow object) and sets the AUTONEXIT property to a logical false.  When AUTOEXIT is set to false, the object remains in memory until it is released, or the variable loses scope.<br>


### See Also
[[APPEND]] Command<br>
[[EDIT]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
