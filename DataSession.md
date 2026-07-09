### Remarks
A data session is a protected environment for tables and databases.  The same database or table can be opened up in different data sessions and they will be treated the same as a multi-user environment.<br>

<br>

### Notes
Data sessions are siloed containers for tables and databases.  Each data session has its own set of JAXBase Settings (controlled by the SET command).  When a new data session is created, the settings are copied from the current settings of Data Session 1.<br>

The FORM class contains the _Datasession_ property and is read-only at runtime. Its value can be <br>
&nbsp;&nbsp;&nbsp;1 - Use the public data session<br>&nbsp;&nbsp;&nbsp;2 - Use the next lowest open data session as the private data session for this form.<br>

A data session created during the instantiation of the FORM class can only be closed by releasing the form from memory.<br>

The _DataSession_ property is read/write at design time and read-only at runtime.  During runtime, the value in _DataSession_ is the actual data session ID.<br>

<br>

### See Also
[[FORM]] class<br>
[[SET COMMANDS]]<br>
[[CLass Reference]]