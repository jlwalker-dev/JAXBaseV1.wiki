Just as in SQL, when working with a DBF table, you can define the scope of records to use.  The JAXBase scope syntax is very similar to most database languages.<br>

### ALL
The ALL scope tells JAXBase to look at all records.  If SET DELETED is ON, then only the records that are not marked for deletion are used.  When completed, the record pointer is set past the end of the table and EOF() will return true (.T.).<br><br>

### NEXT [nRecords]
NEXT tells JAXBase to start at the current record and use the next nRecords.  If the value of nRecords takes it past the end of the table or cursor, the record pointer is set after the last record and EOF() will return true (.T.).<br>

If the record pointer is already past the end of the file, an error is generated.<br><br>


### RECORD [nRecord]
The RECORD clause specifies a particular physical record in the table, ignoring any index that may be in control of the table.  The record pointer will be set to the selected record.  If the selected record is past the end of the file, an error is generated.<br><br>


### RECORD nRecord,nCount
JAXBase Version 2.0 will include new syntax to the RECORD clause which allows you to specify the starting record and how many records to return.  Unlike the standard RECORD clause which specifies an absolute record number, when nCount is included, the controlling index order is respected in relation to the starting nRecord.  Record 1 is at the top of the indexed table if there is a controlling index, otherwise it will be the first record in the table.<br>

If SET DELETED is ON, only the records not marked for deletion are used.  If nRecord is past the end of the file, an error is generated.  If nCount takes the record pointer past the end of the file, the record pointer is positioned after the last record and EOF() will return True (.T.).<br><br>

 
### REST
REST causes JAXBase to start at the current record and return all records to the end of the file.  If an index is in control, the records will be returned based on the index.  When completed, the record pointer will be set after the end of the table and EOF() will return True (.T.).<br><br>


### TOP nRecords
The TOP clause tells JAXBase to go to the top of the file and return the number of records indicated by nRecords.  If nRecords is omitted, 0, or 1, then just the first record is returned.  The record pointer is set past the last record read in and if nRecords takes it past the end of the table, the record pointer is set after the last record and EOF() will return True (.T.).<br><br>


### Note
Omitting a scope, by default, causes JAXBase to only work with the current record.

