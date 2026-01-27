Property | Type | ReadOnly | Description
 -- | -- | -- | --
DataSessionID | Numeric | Y | Indicates which Data Session is assigned to this control. 1 is the public data session.

<br>
DataSessionID is assigned by JAXBase at runtime.  If DataSession is 1, it is assigned to the public data session.  If the DataSessionID value is 2, it is assigned to the next lowest open data session.<br>
<br>
Data sessions are siloed containers for tables and databases. Each data session has its own set of JAXBase Settings (controlled by the SET command). When a new data session is created, the settings are copied from the current settings in Data Session 1.



