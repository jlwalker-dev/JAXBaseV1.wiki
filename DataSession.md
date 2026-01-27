Property | Type | ReadOnly | Description
 -- | -- | -- | --
Datasession | Numeric | Y* | Indicates which Data Session is assigned to this control.  1 is the public data session.

<br>
Data sessions are siloed containers for tables and databases.  Each data session has its own set of JAXBase Settings (controlled by the SET command).  When a new data session is created, the settings are copied from the current settings in Data Session 1.

*DataSession is read only at runtime.