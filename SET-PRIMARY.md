SET PRIMARY TO cIndex<br>


### Remarks
Registers an index in a JAXBase table as the controlling index when the current table is opened.  <br><br>

### Parameters
**cIndex**<br>
Name of index to set as primary.  <br><br>

### Notes
If the index is already registered, it is set as the primary.  If the index is not registered and is related to the currently open JAXBase table, it is registered, the index file name is updated, and made primary in the registry.<br>

You can add an unregistered index to a JAXBase table using the SET PRIMARY TO command and then resetting the primary to the original index.<br>

Registered index file names are in the format TABLEName_INDEXName.IDX and can be referenced either by their index name, their full name, or by their fully qualified file name.<br>

When a registered index is set as primary, it is simply the last index opened and thus the controlling index.<br><br>


### See Also
[[INDEX]] Command<br>
[[SET INDEX]] Command<br>
[[PRIMARY()]] Function<br>
[[SET M through T]]<br>
