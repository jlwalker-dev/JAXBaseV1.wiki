### Remarks
**This section details plans for post Version 1.0 development.<br>**

Some of these improvements will be tested in Version 1 while others are destined for Version 2 which will be written in _C++_ or _Rust_ with a UI framework like [QT](https://www.qt.io/development/qt-framework) for superior cross-platform capabilities.<br>

`<a href="https://www.qt.io/development/qt-framework" target="_blank" rel="noopener noreferrer">QT</a>`


<br>

### Improvements

* Security will become a central tenant of JAXBase Version 2.0 providing native encryption and secure data handling

* Implement precision math routines and data types for scientific and financial development

* Improved transaction handling for tables

* 64-bit Tables, support for indexes similar to the VFP CDX index.  Other options for 64 bit tables will include:
  * At-Rest encryption
  * Broken index detection and automatic repair

* Full JSON support to improve upon what Version 1.0 provides

* Full Unicode/UTF-8 handling

* Multilingual support with Spanish & Russian being amongst the first supported languages

* Improve REST/HTTP client and add server capabilities

* Ability to extend the language using plugins

* Memory mapped I/O and zero-copy databases

* Improved debugging and profiling

* Cloud integration tools

* Improved AI integration and enchanced guardrails

<br><br>

### New Commands & Functions
[[Threads]]  - Making JAXBase a safe, easy to use multithreaded language<br>

[[Parallel processing]] - Controlled on a granular level for optimizing and regulating its use.<br>

<br><br>

### Properties

**RowSourceType**<br>
The _RowSourceType_ property, depending on the control, allows you to specify an alias which must be open.  However, if there is a fully qualified path, such as _RowSource_=C:\Data\States then if the States table is not open, it will be opened in shared mode when the control loads.  If the table cannot be found or is already open in exclusive mode, an error will be raised.<br>

**DisabledDeleted**<br>
ListBox and ComboBox controls will have this new property which has a default of false (.F.).  If true (.T.) then deleted records will be included in the respective controls as disabled.<br>

**Form.DrewsResize** (working name)<br>
Boolean value, when True (.T.), causes the controls on the form to be resized with the form, including font size.  Works in conjunction with the anchor property.<br>

A demonstration of what this property will do can be seen in the VFP Visual MaxFrame by Drew Speedie.<br><br>


<br>

### See Also
[[Class Reference]]
[[Home]]

