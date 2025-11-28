### Data Sessions
JAXBase expands upon the concept of Data Sessions.  Data Session 1 is the default data session, but from there you can create and use other data sessions in your code, essentially creating data silos.  Each data session is a separate entity and allows you greater flexibility, easily set up, and you can even access another data sessions using the SESSION clause found in many commands.<br>

Those of you familiar with Visual FoxPro may remember that forms can have private data sessions.  JAXBase is identical in that respect, but you can also set up a private data session for a program.  One such reason might be to have a routine that does something specific to a SQL database, and you have several SQL databases that you want to have opened at the same time.  If you like, open each SQL database in a separate data session and the data tables and result cursors for each will be contained in their specific data sessions.<br>

Another use case for data sessions will be with threading in Version 2.0, where each thread can have its own data session and not interfere with the other threads.<br>

The number of data sessions that you can define is dependent on available memory.  Data session IDs are numeric, starting at 1 and can go up to the highest integer value, providing enough possible data sessions for even the most ambitious project.<br><br>

### Work Areas
Work areas, which exist in a data session, also start at 1 and go as high as the largest integer value.  A work area holds one table or cursor, and opening another will close the current one.  Since a table or cursor is held in a work area, you can also access that table using its alias name.  An alias name can be defined as a name different from the table name.  Failing to provide an alias name sets the alias equal to the table name.<br><br>

In a command like GOTO TOP, you can also include a work area or alias name using the IN clause.  As an example, if the Customers table is open in work area one, you can go to the top record using the following commands.<br><br>

>`GOTO TOP IN 1`<br>
>`GOTO TOP IN Customers`<br>
>
>`Additionally, if the data you are looking for is in a different data session, you can include the SESSION clause, as well.`<br>
>
>`GOTO TOP IN 1 SESSION 3`<br>
>`GOTO TOP IN Customers SESSION 3`<br>
