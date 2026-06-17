END TRANSACTION<br>

<br>

### REMARKS
Attempts to commit the most recent transaction to the backend SQL database.

<br>

### Notes
Any updates to the database that were made between the previous BEGIN TRANSACTION and the END TRANSACTION are committed. If the transaction is the first or only transaction, the changes are written to disk.<br>

If a transaction is nested, END TRANSACTION causes all cached updates to become part of the next higher transaction level. Nesting transactions requires care to make sure changes made in one level are not overwritten by another level.<br>

If END TRANSACTION generates an error (for example, there is insufficient disk space to write changes to disk), a JAXBase error is raised and changes made during the transaction are cancelled and the transaction ends.<br>

Consider using the [[SQL]] class to Commit and Rollback changes since errors that occur in the class are recorded, and coding a response is straight forward.<br>

### See Also
[[BEGIN TRANSACTION]]<br>
[[CREATE CONNECTION]]<br>
[[SQL]] class<br><br>
[[SQL Functions]]<br>
