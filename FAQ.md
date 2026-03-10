**Q: Does it run my 25-year-old VFP code?**  
A: Probably not, unless you spend a little time modifying it.  JAXBase is designed to force the XBase developer into good programming habits.  Gone is ON ERROR and other MS-DOS legacy commands.  Using JAXBase, you'll have a fully multi-platform (Version 1 is Windows and Linux only) environment that takes advantage of modern programming capabilities while maintaining the ease of use that XBase users love.

**Q: Why not just use Wine + real VFP?**  
A: Because 64-bit execution is on the horizon and no more memory limits.  Further, why keep paying for Windows (time and again) when Linux has so much to offer?  Finally, when was the last time you got an update to VFP?

**Q: Can I sell software built with this?**  
A: Yes – GNU General Public License version 2 (GPL-2.0).  However, be warned that Version 1, like most legacy XBase systems (VFP 9, DBase, etc) does not attempt to meet modern security standards.  Every effort will be made to make it a fully functional, object-oriented, production ready system, but in reality, it's being built as a proof of concept.  Version 2 will be written in either C++ or Rust and implement a cross-platform UI like Qt.

**Q: Will you ever support REPORTS/LABELS?**  
A: The short answer is yes.  The more nuanced answer is yes, but rendering will occur through an external application like LibreOffice.  There are no plans to ever put a report/label rendering engine into JAXBase, though a lightweight rendering engine might become an add-on executable or library.

**Q: Why did you get rid of all those legacy commands?  My application needs to be rewritten!**<br>
A: Most of the commands removed lent themselves to poor programming practices and bad user experiences.  But consider that you have been using a program developed in the last century, and much has changed since then.  If you do not think JAXBase is right for you, then please feel free to continue using what you have.  However, if being able to move to a powerful, open source xBase system that works on both Linux and Windows, then is asking you to update your application too large of a price?

**Q: Why don't you support structural indexes and database containers?**<br>
A: I would say, "see the last question", but it is a bit more complicated than that.  The database container and structural index in Visual FoxPro, for instance, are incredibly powerful and have features that most SQL backends do not directly support.  Further, the local database container was a band-aid to the larger problem of blown indexes and corrupted tables.  Finally, DBF tables have a limit of 2-gigabytes and JAXBase is being designed to consider 2GB of data as a "good start".<br><br>
Since JAXBase supports both SQL Server and MySQL, and in the future will support PostgreSQL and other database back ends, it was decided to keep local DBF tables for applications that do not use large data sets.<br><br>
If JAXBase adds structural indexes and database containers, it will likely be in Version 2.

**Q: How am I supposed to convert my VFP project into JAXBase?**<br>
A: No promises, but JAXBase is being designed to be able to read a VFP project and convert it and various components using a set of conversion tools, all written in JAXBase.  Unfortunately, those tools will not be fully developed until after Version 1.0 is released.

**Q: Can I use JAXBase for production?**<br>
A: First, understand that JAXBase versions prior to Version 2.0 are written in C# using .NET and have little to no modern security features, putting it on par with many of the legacy systems.  Version 2.0 will be written in C++ or Rust and will be designed from the ground up to address modern security concerns.  If you want to create an application, feel free, but be aware of the security concerns inherent to many XBase systems.  For small applications or systems not directly facing the web, JAXBase Version 1.0 may prove to be a valuable tool.

**Q: Why were reports and labels made into classes?**<br>
A: Great question!  The report system was originally developed under MS-DOS and support for Windows was done by creating wrapper applications or other… well… "kludges" is the word I am hesitating to use.  Why should JAXBase build upon an MS-DOS-based reporting system and not take advantage of open-source solutions?  Eliminating the in-language report preview rendering engine eliminates needless overhead and makes it easier to offer a cross-platform solution.  Finally, interfacing with a cross-platform open-source office suite allows the creation of WYSIWYG reports that can be saved in different file formats.<br>

**Q: I notice there is a Barcode class.  What is that about?**<br>
A: Barcodes are used extensively in industry and commerce, and the lack of direct support in the xBase language is a stark reminder of its age and lack of advanced thinking by those who brought it into the new century.  JAXBase will support reading and writing barcode images using ZXING and/or other open-source solutions.<br>

**Q: What happened to the ON ERROR command?**<br>
A: Again, sloppy programming leads to sloppy results.  It is time to learn about the TRY/CATCH command to capture errors, or use the AError array and Error method if dealing with a class.  Ad-hoc error handling is so last century.

**Q: Why did you get rid of the SYS() Functions?**<br>
A: The short answer is, "Microsoft".  Granted, there is a good chance that nobody at Microsoft will ever speak the word "JAXBase", let alone care about what is happening in the XBase world.  However, going out of the way to make sure there is no valid reason for the nice Microsoft Lawyers to start writing letters was considered prudent.  Besides, the SYS() functions always seemed more like a kludge and less like a solution.

**Q: Will JAXBase work on tablets or phones?**<br>
A: JAXBase is being designed to run on Linux and Windows desktops.  While it is possible that tablets and phones, which are predominantly Android or IOS devices, will be supported in Version 2.0, that is too far down the road to give a realistic answer.  All I know is that C++ and QT seem to be fine tools for creating even broader cross-platform support.

**Q: How will you be able to support JAXBase if you don't charge for it**<br>
A: Let me explain my thinking.  I'm terrible at business, and I'm terrible at choosing business partners.  I've owned several businesses, and I eventually ended up selling or closing each of them because I hate running a business.  Finally, I'm not doing this to make money, rather this is a project that interested me and will keep my interested for several years.  Once JAXBase Version 0.6 is released, I expect to allow other interested people to participate.  Eventually, years from now, I will step away from JAXBase, and if it has a following, I won't be needed; if it doesn't, it won't matter.

