Logging is the act of recording events that occur in a system for later review.  Some systems create logs of just errors, some include warnings and unusual events, others make it possible to log nearly every action taken by the user.  The degree of logging is completely up to you, but for a large system, logging can be a vital part of debugging and maintaining a system.<br>

There are a few ways to perform logging, such as writing to a table, writing to a text file, or sending a message through the network to a log server.  While some would not consider logging to be important, it is much easier to debug an issue when there is a record of the problem.

Some of the pros and cons of logging come down to the following.<br>

Pros | | Cons
-- | -- | --
 Creates a record of events<br>Provides details of issues<br>Performance monitoring<br>Can enhance security<br>Compliance and auditing<br> | | May slow the system<br>Increases disk usage<br>Potential point of failure<br>May log sensitive data<br>Alert fatigue

<br>
Starting with the cons, slowing down the system can be a real concern with a high-volume system.  Logging takes time and resources, which may affect performance.  You must be judicious in what you choose to write to a log file.  The increased disk usage can be significant and creates a new point of failure.  Running out of disk space or experiencing a corrupted log table can cause a system to completely fail.  The danger of logging sensitive information is quite real, especially when working in the medical or financial industries, where there are laws with significant penalties protecting customer privacy.  Finally, a poorly designed log or log viewer can cause users to skip regular viewing of events because it takes too long and there is simply too much trivia to wade through to see if there is anything important.<br><br>

On the plus side, creating a permanent record of events provides clues as to what happened when an error or unusual event occurred.  Logs can also provide information on performance, allowing you to determine if an area of your system needs tweaking.  Additionally, having a log of failed attempts of user access can point out potential hacking attempts.  Finally, some customers need a permanent log to meet compliance and auditing requirements.<br><br>

### Types of Log Files
There are two main types of log files.  The data table and the text file, and they provide different advantages and disadvantages.  The data table typically takes up more space and is less flexible because of the fixed size of fields.  It is also easier to corrupt a data table, which will prevent adding new records and may even crash the system.  However, a data table will allow much faster speed of viewing and searching and can make it much easier to filter out unwanted events.<br>

Text files are by nature quite easy to create, seldom cause problems with the program in terms of creation and updates, and usually take up less space and are faster to update as long as their size does not go beyond some reasonable limits.  Converse to that is that a text file can take a lot longer to scan and search for specific events.<br>

To get around some of these issues, you many decide to use both types of log files, where you create a text log file for speed and fewer risks of crashing and then create an application that loads select information to a database.  The application can be set to parse and prioritize events, allowing you to filter out only what you want, making certain data quickly retrievable.  Further, that separate application will have the time to send out alerts via email or other means without interrupting the flow of the main application.<br>

The text files may hold a lot more data than is written into the log table, preventing clutter and fatigue for the person whose job is to check the logs.  Since there really isn’t a good reason to log information valuable to developers for debugging issues, and many audit logs are never looked at, you can simply compress the original text files and move them to a folder or external long term storage device.  Then the data is still available should someone need them.<br><br>


### Creating the Text Log File
One problem with a text-based log file is formatting the information so that it is quickly read and easy to identify an audit trail from a high priority concern.  Using the JSON features in JAXBase is one way of solving that issue.  For instance, an audit trail typically does not need to include program information that a developer might find useful, and an error log certainly does not need to include changes in prices or quantities.  However, both need basic information like date, time, the operator, and other common information that can be used to understand where the record came from and how it fits into what happened that day.<br>

A record written using JSON can contain common information used to detail what each log record needs and have different information written depending on the type of log it contains.  Furthermore, a JSON string is formatted, which means if something goes wrong with writing that record, you'll know about it as soon as the application that converts the text file is run.<br>

As an example, once customer had a workstation that seemed to be working perfectly, yet when the log files were inspected, the information written by that workstation was gibberish.  Unfortunately, the data was written in a fixed field format, and the conversion application did very little error checking, thus days went by before someone realized there was a problem.  Had JSON formatted data been used, it's very likely that problem would have been quickly found and corrected, which in this case was to reboot the workstation.<br><br>

### Converting the Text Files
Since many businesses us servers and even more have one or two older machines sitting around in a closet, it is usually a simple matter to set up a separate task on a machine nobody uses to convert the JSON files and send the desired information to a database.<br>


The application should be created to allow users to decide what they want to convert and have the flexibility to write the different types of records to separate tables in the database.  In that way, you can create separate viewing applications to provide specific users just the data they need quickly and efficiently, providing the end user with a polished look and feel, and more importantly not wasting their time with minutia.<br><br>

### Alerts and Notifications
The final piece to a well-designed logging system is getting important information out to those who need it in a timely manner.  An inventory manager needs to know when stock quantities have dipped below reorder levels but typically does not need that information as quickly as the IT manager needs to know that there have been several failed logins over the past few minutes.  Having the ability to set detection levels of specific events and the priority and means of sending alerts creates a very useful system for the customer.  JAXBase includes classes and tools that will allow you to send SMS alerts, emails, or event notifications to a user's desktop.<br><br>


In conclusion, a well-designed and implemented logging system can not only provide vital information to the user, but it can also make your system stand out from competitors and convince potential customers to take advantage of your experience. <br>
