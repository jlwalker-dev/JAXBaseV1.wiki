Property | Type | ReadOnly | Description
 -- | -- | -- | --
Datasession | Numeric | Y* | 1 - Use the public data session<br>2 - Use the next lowest open data session as the private data session for this form.

<br>
Data sessions are siloed containers for tables and databases.  Each data session has its own set of JAXBase Settings (controlled by the SET command).  When a new data session is created, the settings are copied from the current settings in Data Session 1.<br><br>

*DataSession is read only at runtime.