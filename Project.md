## Current Status - December 21, 2026
Code cleanup continues.  I'm using GROK to help out with some of the logic review.  I have a table editor PRG in the works and it will be part of the V0.6 release.  I also have a VFP to JAXBase form conversion PRG, but I won't release that until I have class definitions working.<br>

I've got visitors coming for the holiday, so I doubt I'll get much done until mid January.<br>

I hope everyone has a very wonderful holiday season and wish you all the best.<br>

<br><br>

### December 15, 2026
I'm taking what time I can during the holiday season to work on getting V0.6 ready.  This version is really starting to feel like an XBase development system but the editor has a long ways to go.  It needs syntax color coding and a good testing of the control logic.  It also has a few minor problems with file handling.  It doesn't loose your code, it just acts a bit odd from time to time.  Especially with naming a new program.<br>

I have the inital ERR file now being created during a compile which creates a FILE.EXT.ERR file.  The reason for that is there are a lot of new extensions and the only way to tell the difference between a PRG and a form (PRS) error file is if the original extension is part of the name.  The source file extensions will finalized before V0.6 is released and the current partial list is as follows:<br><br>

Source Extension | Compiled Extension | Type
 -- | -- | --
PRG | FRX | Program
PRS | FSX | Form
PRM | FMX | Menu (V0.7)
PRP | FPX | Popup (V0.7)
PRV | FVX | Class library (V0.7)
PQR | FQX | Query file (V0.8)
PRJ | JXA | Project file and JAXBase compiled app (V0.8)

<br><br>

I found a check box in the project setup that allowed WinForms to be included in the project and turned that off.  In turn, that caused me to have to rewrite several code blocks that contained WinForm references.  Can't have that stuff in a cross-platform system, after all.<br>

My current task is to make a table editor with JAXBase source.  Doing that is allowing me to find and fix a seveal logical errors in the code; the SCAN/ENDSCAN code made me wonder what time of the early AM I wrote that code.  Regardless, everything is coming together quite nicely, but now I'm working out the best way to deal with the DO FORM command.  I'm also working on a SCX converter that creates a singe file with all of the SCX classes and code found in an SCX, bundling them into a single source code file.  However, I'm lacking an elegant way to make the DO FORM work with such a file.<br>

The grid class is going to get some extra attention as the table editor relies on it so heavily.  That's a good thing as XBase can't really function well without a good grid class/browser.<br>

I've thought of creating an XML or JSON file that describes the form, but I'm not liking that as it really would not allow ease of debugging.  I'm going to let it simmer for a while, but this is the remaining blocker for this verson.  I expect to have something figured out by January and then I can make a commitment as to when the V0.6 Windows installer will come out.  If I still don't have a good way come mid-January, then I'll continue on with the table.<br>

I'd really like to have a clean SCX converter and DO FORM support before this release, so I may bump release back a bit further than currently planned.<br>

My real complaint is that about every tenth thing I fix breaks something.  It's never something big, but it typically highlights something that I forgot to consider and need to work into the system.<br>

<br><br>

### December 5, 2026
The holiday season and work are putting a crimp on my time.  I am intend to create a distribution package in January so that people can install JAXBase onto their Windows 10/11 computers.  A Linux distribution will appear in Version 0.8 late next year.<br>

The distribution will include the JAX folder which contains test programs, programming tools, and support files.

<br><br>

### October 29, 2026
I'm back into the GRID class and have worked with GROK to figure out most of the problems.  The ability to edit a cell's contents appears complete, but the logic to save it to the underlying table or cursor is not yet completed.  Once that's done, saving the data back to the SQL engine will be next.<br>

After the GRID and SQL classes are working at 70%, the next step will be to see what it will take to declare Version 0.6 done and how to create an installation package for Windows.  As stated before, the Linux installer will likely be coming in Version 0.7, but may slip to 0.8 if things get too complicated.<br>

At some point the idea of a text-only version for Linux servers capable of running under SSH will be entertained.

<br><br>

### October 14, 2026
Found some time to read up on how to fix the mess I made with the settings and got everything working again.  There's a lot I don't yet know about Git and need to learn in order to get everything to be cross platform compatible.  Version 0.6 will be Windows only, but I'll try to figure out how to get it to work with Linux by the time I release Version 0.7.<br>

I'll be testing the MySQL/SQL Server basics and once I'm satisfied the basics are done, I'll add PostgreSQL to the mix and we'll have a functioning cross-platform SQL backend.

<br><br>

### October 10, 2026
I have done some MySQL work now that I've got a working MySQL Server, but when I try to push, the code is not appearing in the main.  I don't know what's wrong but I am working on it.

<br><br>

### September 19, 2026
With the hot weather still hammering the East Coast, I decided to take a few weeks off from coding.  During this time I took the opportunity to learn more about Linux by building a MySQL Cluster and an API/Microservice cluster under Ubuntu 26.04.  I'm waiting on a few more parts to finish a PostgreSQL server and a test machine for JAXBase Linux builds.  I've got two machines running older Ubuntu distros (fully patched) to confirm that you can use something older.  All of this will help me finish the MySQL and PostgreSQL engines and help realize my goal of a v0.7 Linux version.<br><br>

BTW, I am really getting into Ubuntu and am thinking of making Linux the main development OS for Version 2.

<br><br>

### August 1, 2026
Grok has benefitted greatly from the purchase of Cursor.  I can see a similar "thinking" process between the two systems.  

The grid, column, and header classes are nearing completion.  There is a big difference between VFP and JAXBase right now in that the input object (typically TextBox) is not directly addressable because the column has a ColumnType property that defines what type of column it is.  I like that a lot better, but I'm sure Version 2 will need to be able to address the underlying input control.  If it happens in the C# version, it will only be because someone took interest and decided to help out.  However, ColumnType is here to stay, as I never intended to make a VFP clone, rather a worthy successor.

One important note is that I intend to make a **Windows installer** for JAXBase when Version 0.6 is complete.  I will attempt to make a **Linux installer** for Version 0.7 but can't promise anything, as there are a few more wrinkles to contend with than the online documentation suggests.

<br><br>

### July 29, 2026
I have begun to wonder if AI has scared everyone.  Personally, I think it's pretty cool for dev work, and I'm beginning to use it more at work.  However, I've got something here that is starting to turn into a real XBase language, and I've gotten exactly one remark in the months that I've worked on it.  I had expected a couple of people to take enough interest, by now, to contact me about JAXBase.  Regardless, I continue to move forward.

The grid class is starting to shape up, though there is quite a ways to go.  My biggest concern is making it easier to use than the VFP version.  Along that line, one of the ideas I'm implementing is that the data binding does not actually get set up until the RecordSourceType value is set.  This means you can change the grid properties at will before setting that value with no harm/no foul.  Once the RecordSourceType value is set, everything changes, and you should mostly be done with updating properties.

Someone who's worked with C# and Avalonia grids will likely look at my code and say, "Wait... What?  Why do you do that?" 

The simple truth is that everything that's been done was the only way I could, with my limited knowledge, get the grid working in a manner similar to the way VFP works.

Cell editing is next on the agenda, making sure the new value gets back to the underlying writable array or cursor.  Additionally, the ability to add a record or mark one for deletion will get the grid class pretty close to the 70% mark.

<br><br>

### July 19, 2026
The first attempt at rewriting the grid class ended in a successful display of data.  However, this success simply means there is now a lot of work left to be done.  Currently, you can't change the cell contents, and even if you could, there is no tie-in with the underlying array, cursor, or DBF.  Next steps are to correct those deficiencies and get the grid class to 70% or better by the end of July.<br>

The grid was the big blocker to moving forward, so expect news on Version 0.7 around the beginning of September.<br>

<br><br>

### July 12, 2026
The language pack logic has passed its proof of concept.  There will be a lot yet to do to make JAXBase capable of being multi-lingual, but what's left is just cut, paste and some clean up.  The program that was run using the Spanish language pack was:
	
	* Prueba SQL
	limpiar todos
	cerrar todos
	
	establecer hablar deactivado
	establecer confirmar activado
	establecer campana deactivado
	
	limpiar
	
	conexion = crearobjeto("sql")
	
	con conexion
		.motor = 1
		.servidor = "merlin"
		.tipautenticacion = 2
		.controlador = "SQL Server"
		.basedatos = "JAXtests"
		.idusuario = "sa"
		.contrasena = "abc123"
		.conectar()
	
		si .aerror[1] == 0
			? "Conectado"
			rc = .ejecutar("select * from phonebook")
			? rc, "registros en phonebook"
		sino
			? "No se pudo conectar"
		finsi
	fincon
	
	conexion = nulo
	
	listar estructura
	

Sorry if the translation of certain words are weird or just plain wrong.  _No hablo español!_  <br>

There's a lot I don't know about what's expected for multi-lingual support, so I'm erroring on the side of caution and leaving quite a few things in english-only.  Such as field types: _CREATE TABLA AGENDA (Nombre C(50), Telefono C(20), NOTAS M)_<br>

Further language pack development will occur as the system progresses.  After Version 1.0 will be when language support for SQL engines starts to show up.<br>





<br><br>

### July 5, 2026
I have the initial English and Spanish language packs in the code.  Eventually the Spanish language pack will be an external package, but for now it's internal to streamline testing.<br>

Right now, if you load the Spanish language pack, you'll get the IDE and command box and be able to do anything that has an equivalent English translation, like DIR.  Beyond that, it's not wired in yet and will fail if you use Spanish commands.  I'm going to write a few small programs and have GROK translate them to Spanish so I can hopefully get everything wired up correctly.<br>

I still haven't decided to keep or toss accent marks, so for now I've tossed them for the commands and left them for messages.  I'll let others decide what's best.<br>

The language pack actually just smooths things over at the UI level, so the source code is translated to English and the messages are actually pulled from dictionaries and displayed on the screen.  This is going to take a couple of weeks, minimum, to get things right.<br>

<br>

### July 4, 2026
For those who celebrate it, HAPPY FOURTH!<br>

I decided to see how much effort it would take to make the system multi-lingual and I used GROK to create a Spanish language pack.  It was my  decision to remove accented characters, but I'll be happy to let someone add them back when they check the grammar and spelling.  Technically, it would take very little to create a utility that would change user code from one language to another, but I'm not going to worry about that right now.<br>

True multi-lingual will have to wait for Version 2.0, which will also introduce all character information supporting double-byte character sets.

The English language pack will be part of the core system and used as a back if a command, error, or other part is missing from a language.  Further, before Version 0.6 is released, the Spanish and French language packs will be external add-on DLL (for Windows) files.  Version 0.6 will have a Windows installer and by Version 0.8, the Linux installer along with external libraries will become a priority.<br>

Further, by Version 0.8, some of the non-core classes are going to be moved to add-on files, including some of the web classes, report, printer, barcode, and AI classes. This will go a long way to keeping the JAXBase core EXE streamlined.<br>

Enjoy the weekend.<br><br>

### June 29, 2026
Once the SQL class was cleaned up enough for serious debugging, it was obvious that, without a browser, debugging was going to crawl along.  After a long weekend of working on a read only browser compound class, the ROBrowser class was born.  It's helped clear up several of the problems the grid class, though the idea of having to load the entire table before displaying the grid is still a problem.  If Version 1 was ever going to be anything other than a proof of concept and preproduction development product, it would have become a priority.<br>

Once the SQL Class has SQL Server and MySQL debugged and working at 70% or better, work on debugging the rest of the classes to get them at 70% or better will be the next task.  Once that's done, hopefully by Labor Day, more of the documentation will be finished up and any must-have commands or functions needed for a table and screen editors will be the final concern for this version.<br>

Then it's onto Version 0.7 which will be were the attempt to remove the need for remote views/cursor adapters is investigated.<br>

<br>

### June 19, 2026
The SQL class and engines are being reworked to fit in with new flow logic.  I've also been investigating on a way to implement local DBF table buffering which may help me in my quest to tie SQL tables into DBF table commands like SKIP, LOCATE, etc.  I know that Remote Views are how VFP does it and I've considered doing that, but I feel it would be cleaner and easier for developers if I made the whole remote view system as transparent as possible.  If I do support the VFP Remote View, it will be on top of what I create and as an extra layer to make it easier to convert a VFP project.<br>

Documentation and additional propery/method support is being included in many classes, though some will remain at basic functionality until Version 1.0 is released.<br>

I've had my eye on Raspberry Pi/PICO projects for a few years and I've decided this is a perfect time to spend one or two evenings a week putting together some basic projects that are not much more than get a module and then copy/paste Python code from the internet.  They will all include some sort of TCP or HTTP server for JAXBase to connect and extract data.  One of the Raspberry Pi projects will be using an SMS HAT and will be one way that JAXBase can support SMS communications.<br>

The SMS class and a few other classes and features are going to be removed from the core system and made into add-on JBL (JAXBase Library) files designed to provide a way to extend the JAXBase language.  JBL files will also be how JAXBase becomes multi-lingual capable.  English language prompts and messages are going to be moved to a **jaxlang-en.jbl** file.<br>

I've got my SQL Server up and running full-time so that I can start testing and refining SQL capabilities.  I'll be ordering a 16GB Raspberry Pi 5 to load Ubuntu and MySQL so that I can get basic support set up for that engine.  I don't think I'll get to PostgreSQL until next year.<br>

I'm going to take another stab at grids, soon, to see if I can't get a browser window working in order to make JAXBase look like a serious project.<br>

As I'm finishing off Version 0.6, I'm going to plan on creating a Windows installer.  If I can figure out the Linux .Net system and get it running, I'll also make a linux distro.  I expect to get a Version 0.6 installer avalable by early October.<br>

<br>

### May 25, 2026
I need a second dev box so I can perform proper testing for internet and intranet communications.  I know I can run 2 instances of VS, but I've run into problems with that in not finding out until much later that there are problems when running two separate boxes.  I've decided that since I already have Visual Studio on my **8GB Raspberry Pi 5**, I might as well download and compile the code.  I don't need it to do much more than compile cleanly and do a couple of simple commands to consider it a complete success.  If I can get that, I'll see a path for Linux and start saving up for a new workstation.

I can tell that GROK has been stupefied.  Up to a week or so ago, I was getting fantastic help from GROK, now it's back to an improved version of the one in January.  I actually had a doom loop the other day, something that I would get all the time in January, but by February I didn't see anymore.  I get it... GROK's subscribers have been going elsewhere and there's a lot more short-term money in renting out Colossus that improving GROK.  However, I really like GROK and have been doing some great work with it and hate seeing the poor beast get dumbed down.

<br><br>

### May 22, 2026
GROK seems to have greatly improved in code generation but still lacks what other code generators seem to be able to do.  However, it's $30 a month and if I go about the process correctly and I've got a process that greatly improves my throughput while maintaining a credible amount of understanding of the code.<br>

I've been working on web classes and have a working TCPClient.  I've coded and (very) lightly tested the TCPServer, HTTPClient, HTTPBox (display and navigate HTML), and a NOSTRClient.  I've also got an MQTTClient that I'll be testing soon.  In all, it's been a pretty productive ten days, considering I only work on the project on my spare time.  I've decided to drop most of the remaining extra web classes (PIPE, IRC, etc) as they can always be added after Version 1.0 drops.<br>

I'm also going to need to make a decision on how to handle the private keys I'll be generating.  I could store them using a web component so that JAXBase never sees the key, but then I can't easily move that key to another workstation or store it for safe keeping.  For now it's strictly an open key in memory, but I'll do some research before I move onto Version 0.7, with at least setting up an easy to implement encryption capability in JAXBase.  I'm not going to try to work with anything that's quantum protected as that can wait until Version 2.  I'll probably just go with something fast that provides an annoying level of protection.<br>

<br><br>

### May 12, 2026 - Start of Version 0.6
All of the goals for Version 0.5 have been met and it is time to move on to Version 0.6.  The [[Roadmap]] has been updated to show expected completion dates and goals required for each version.

I will be setting up a JAXBasePRG Git site which will contain JAXBase source code of the various tools, sample, and test programs written for JAXBase and a link will be published in the README when it's ready.

<br>

### May 2, 2026
I'm packing more code into V0.5 as I'm putting things together, because I'm realizing that I can get several things, like ON ERROR and other language constructs, working with minimal additional effort because the infrastructure is now there.  I've written up a lot of notes and am going to move onto V0.6 after I've debugged TRY/CATCH and ON ERROR logic, and get ComboBox/ListBox working for row source types for 0-None, 1-Values, and 5-Arrays.  

I realized that supporting anything table related means that I need to add events to the DBF code to detect when the the table is opened/closed, the record pointer moves, a record's deletion status changes, or a field is updated.  May also need to create an event for when the controlling index is changed, but I'm not sure on that.  That's all stuff that needs to be finalized by V0.8.<br>

Try/Catch had several restarts as I was forced to really get into a deep dive on expected execution flow and handling.  I'm happy to say it looks like I got it smoothed out with some not-quite-minor updates.<br>

<br>

### April 22, 2026
Before moving onto the ListBox class, I have decided to add RowSourceType=2 (alias), 5 (array), 6 (field list), 7 (Files), and 8 (Table structure) to make sure the new logic is sound and will make it possible to accurately emulate how VFP List and Combo boxes work (with some planned improvements and extensions coming before Version 1.0).<br>

The remaining types (3 - SQL, 4 - Query, 9 - JSON, and 10 - Collection) will come at or around the initial release of Version 1.  Type 9 will depart from VFP as I believe JSON support makes more sense.<br>

<br>

### April 19, 2026
ComboBox _List_ & _ListItem_ properties now debugged.  Both required new data types which (at this time) are not available to the JAXCode developer.  The _List_ property uses the new datatype M, and datatype E is a dictionary.  At first, I was thinking that adding a C# style dictionary to JAXBase would be quite handy, but I realized that the Collection class was basically the XBase version.  True, the XBase version only allows numeric keys, but I'm going to hold off on any new data types until after Version 1 is released.

RowSourceTypes 0 & 1 (which are essentially the same) work nicely.  I've got the basic logic set up for type 5 (array) but will wait until I have the ListBox debugged before I tackle that.

I'll push the latest update and announce the start of Version 0.6 development once I have ComboBox and ListBox debugged for RowSourceType 0, 1, and 5 and I've got the PRG editor able to be tied into the system.  Of course JAXBase has an internal editor for PRG files and memo fields, but JAXBase will have the ability to use an external PRG if pointed to the PRG or JXP file.  I'm not sure an external PRG editor will be that big of a deal, but there are some pretty creative people out there who might come up with some wonderful ideas.

<br>

***
### Opinion
***
I've been watching the "AI revolution" for several months and I'm finally to the point of saying something about it.<br>

I've been using Grok. When it comes to coding, Grok is fantastic at distilling manuals and discussions down into easy to understand "lessons" with example code that almost always works.  Basically, a dynamic C# Code Bible that can walking you though the lessons.<br>

Grok is also quite good at digging up and regurgitating code at the junior grade level.  However, if I try to do something that has no close match out there in the world, it's easy to get into a doom loop where Grok keeps switching back and forth between a few bad ideas.  I see that other AIs have the same problem.  At the first sign of entering a doom loop, I tell Grok to forget everything after a certain timestamp, and I switch over to using him as a C# Bible while I figure it out myself.<br>

I just wish that AI had come along a few years earlier, because I know that parts of the system would have been quite different and more streamlined had I had the ability to toss ideas and get coding advice early on. (Remember, I'm a seasoned VFP developer, not an experienced C# developer).<br>

In regards to what's happening today, I think that the current AI claims are mostly hype and any company blindly replacing it's creative workers en-mass with AI is going to get exactly what they deserve.  I'll have no pity for those idiots.<br>

Do I think AI has a place in the workplace?  Most definitely YES!  I've been using Grok both as a mentor and JR developer.  Grok is a fantastic search engine and can do a pretty good job of coding drudge work if you give it a clear prompt, stick with drudge work, and don't try to do too much at once.  The more complex coding is best left to a human, unless someone else has already done something very similar to what you want done (which by definition then becomes copy/paste/refactor drudge work).<br>

I'm near retirement, but I'm not going to drop out just because AI is here.  It's a new tool, and I've never feared learning about new tools.  What I do think is that until they have an AI that is concerned about the end result (fanciful thinking at this point), then it's going to be nothing more than a fantastic search engine, decent Jr developer, and dynamic Coding Bible for developers.  I think a smart Junior Dev who puts in the time doing drudge work and using AI as a Coding Bible, mentor, and search engine should excel beyond Jr level much faster than those that don't use AI.  Mid-Level developers need to be well versed at using AI and knowing when it's best to just write the code yourself.  Senior Devs will likely be engineers and managers that layout the road map and makes sure everyone is "doing it right".  Senior Dev work may not be as fun, anymore, but it should be interesting for the right people.<br>

As for the job market, I think the closest analog is post-Y2k.  Companies are suddenly ***believing*** they are overweight on the employee side, but in a year or so, a lot of the developers that keep working on their skills will find a good job market again.  I went through the post-Y2k, kept up with my skills development and worked anywhere doing almost anything to keep the lights on.  That very painful period lasted almost 18 months.  So have faith, do what you have to do, and keep working on your skill development.<br>

Finally, I do believe that AI is going to threaten Open-Source development.  Right now the law basically allows AI companies to rip-off and ignore copyright/copyleft laws.  This will have to change.  I don't think you have a valid argument that AI is like a human who is learning by using existing materials.  It's quite obvious that AI is not creating new product, rather it's regurgitating what already exists.  THAT is a violation of copyright laws and I expect it's eventually going to bite those companies in the hind-quarters unless they can pull the classic trick developed by certain people (*cough* Bill & Steve) and get .Gov to ignore/approve their blatant violations of existing laws and hypocritical enforcement of those same laws to protect their empires.<br>

Admittedly, the post 1980's jurisprudence record is leaning pretty hard against me.

----------<br>

<br>

### April 17, 2026
The ComboBox basics are working correctly and the infrastructure will easily support ColumnCount greater than 1 and should work exactly like VFP common uses.  Lots of testing left to do as this is actually a fairly complex control.  Will start with ListBox soon, but since there is a lot of identical code between the two, it should go pretty fast.<br>

I'll drop the current code with those updates after ListBox is fixed.  That will also likely be the end of V0.6 and the start of 0.7 where I'll be addressing any short-comings in visual classes and getting the basics of the non-visual classes working.<br>

By the end of V 0.7, I expect to have all visual classes working to documented specs and include the first version of the following open-source JAXCode based editors.<br>
* PRG Editor
* Table Editor
* Form Editor
* Class Editor
* Project Editor

I'm very serious about making all of the editors open-source and JAXCode based.  I don't want to hide anything behind the IDE that could be written in JAXCode.<br>

I'm also going to take a couple of my VFP projects from some years back and see what challenges pop up to convert to JAXBase.  That will tell me a lot about future direction of the language.<br>

<br>

### April 12, 2026
I realized I took a wrong turn with ComboBox and ListBox classes and had to come up with a solution to the linked arrays in those two classes represented by List and ListItemID arrays.  I could have just set up two different arrays, but quite frankly, that would have been a nightmare.  So I had another Grok session to figure out how to set up two "linked arrays" together using a common dictionary.  I'm taking my time as this is a fairly fussy bit of logic.  However, I'll update the code once I have the ComboBox working for RowSource 0 & 1 and then get ListBox updated for the same.<br>
<br>
The good news is that this same concept lends itself as a solution for the list/combo boxes will work to get the Collection class running like people would expect.<br>
<br>
Once I the list/combo box classes are working, I'll declare the project as V0.6 and start working on V0.7 where the goal post is to have visual classes fleshed out fully, non-visual classes set up for basic functionality, and basic SQL functionality working for MSSQL Server and MySQL.<br><br>

<br>

### March 28, 2026
With a little help from Grok, I was able to quickly pinpoint the issue and the left/top properties are set again after the form has rendered.  Top seems to be the only property that's having trouble, but Grok says Left can also be a problem under certain conditions, so I added that to the helper routine.  I expect I'll need to add some recursion once I add Container and PageFrame/Pages to the testing list, but that's a minor consideration.<br>
<br>
I have a feeling that I've still got way more code than needed, or at the very least a lot of the work is being done too soon in the process.  It was perfect for WinForms, but Avalonia is a beast of a different color and if it turns out that I'm right, then I'll stop everything an fix it.<br>
<br>
However, the good news is that inline property setting works great! You can send a string that has legal property assignment statements delimited by semicolons and save a bunch of lines of code.<br>
<br>
I don't know about the community, but I think that one line:

	olbl = CREATEOBJECT("label",[Name="lblTest";Width=75;Height=19;Caption="Testing...";Left=10;Top=100])

Is way better than all of this.

	olbl = CREATEOBJECT("label")
	olbl.Name="lblTest"
	olbl.Width=75
	olbl.Height=19
	olbl.Caption="Testing..."
	olbl.Left=10
	olbl.Top=100

With that out of the way, I am spending time on the Class Reference documentation pages in the Wiki so that the documentation can be used as a guide by devs and users.<br><br>

<br>

### March 27, 2026
I decided that it's time to push the code to GitHub and I'll be starting my campaign to raise awareness.<br>
<br>
However, my main push is to get the documentation up to speed as I believe that the documentation should direct development and not the other way around.  When I have the Class Reference page updated for most of the visual controls, I'll officially announce version 0.6 for JAXBase.  At that time, I'll also consider adding collaborators to the project.<br>
<br>
When I get a chance, I'll debug the inline properties for the CreateObject() function.<br>

	* This label won't show up at the specified location
	olbl = CREATEOBJECT("label",[Name="lblTest";Width=75;Height=19;Caption="Testing...";Left=10;Top=100])

<br>
After that's fixed, I'll start working on the ANCHOR property.<br>

<br><br>

### March 19, 2026
The async upgrade is done and dialogs work, now.  It was tough weekend of work, but on the bright side, the async work I've done takes the first step towards implementing threads in JAXBase, which I was under the firm impression would need to wait for Version 2.<br>

However, I've been forced to face another very hard truth:  A lot of the FoxPro and VFP code I wrote over my 40+ year career uses the ON ERROR command, and as much as it should go away, doing so will be a big blocker in adopting JAXBase.  There is just too much code out there that relies on the ON ERROR command.  Just as there is far too much code out there that relies on needless macro substitution.<br>

The ON KEY LABEL setup is done but I need to get the form registry up and running before I can do anything with it.  After some investigation, I'm convinced that keeping strict tabs on form creation/destruction will make it a lot easier to do make certain tasks act very much like you would expect them.<br><br>

### March 16, 2026
I discovered a very hard truth on on the 13th.  Avalonia is very async centric and the only way I can use dialogs is by converting the project to use **async Task<>** where needed.  I spent the next three days updating about 60% of the code, modifying calls and logic because you can not have an OUT or REF in an asyc call.  Some of the code is kind of ugly, but it works!  I'll get to cleaning it up this week.<br>

There is a small chance that I will not need to delay release to the end of April.  I'm not sure that means end of March, but I think it's going to be close.  I'm behind schedule and I absolutely do not want to release V0.6 until I have the docs in better shape and a couple of example PRGs that actually do something.  I'm hoping that the async update will help resolve (or at least point out what's wrong) with the Black Screen of Confusion, mentioned below.<br>

I'll give grids and text decorations on last shot before tabling them for later.<br>

I was gong to take a stab at getting the basic AI class for V0.6, but I realized there is just too much that needs to happen with that.  I'm going to build gaurdrails into the language so that if the AI API is in use, limits are automatically set on what can happen.  For instance, when there are no modifications to the setup, the code will only be able to access the specified default folder and have read-only privileges.  You will have to set up access to anything and everything beyond that.  The theory is, if the code has strict guardrails, then an error in logic should help prevent unintended access.


<br>

### March 10, 2026
Conversion to Avalonia has gone much faster than expected, thanks to Grok.<br>

The IDE shows promise and I can't believe how nice it works under Avalonia.  Windows do not yet render in the IDE because I haven't taken the time to do it, but I've got the basic code that will make it possible to visually render windows within windows (the command box being my proof).  For those not familiar with Avalonia, rendering a window inside a window appears to be verboten.  You can, however, set up a canvas to look and act like a window (a canvas is analogous to a VFP container), which will then render just fine in a real window (like the IDE).<br>

The grid class has become a problem and while it renders nicely, you can't see or edit data in the cells.  Further, there is a problem in the system that I call the Black Screen Of Confusion (BSOC) where the main window renders, but the size is wrong and the client area is black.  This happens when certain types of properties are set in a couple of different classes. Up to this point, it was a "so what?" as I was easily able to work around any of the conflicts.  However, trying to alter the data bindings after initialization seems to be a problem.  For now, the grid is on hold while I work on the other classes I want to get into the next version.<br>

I have the beginnings of a process that will allow the creation of APP files that will hold all programs, images, etc.  Since the grid is not working correctly, I can't continue my work on the project manager, which is written in JAXCode.<br>

I've developed an image resource library to make handling images easier.  The Line, Shape, Picture, Container, and PageFrame classes appear to be minimually functional.  I will be working on sound and video next.  After that will be the cleanup of MS SQL support.  I don't have a MySQL server right now so I won't try to get that ready until Version 0.8 is ready to be released.<br>

<br>

### March 02, 2026
Toolbars and Menus are working well enough to let me start working on Grids.  Once I have a minimally functional grid, I'll get into OptionGroup and OptionButton classes.  My plan is to have the SQL (SQL Server support), Sound, and Video classes also working in V0.6, but that largely depends on how long it takes to get the Grid class up to minimal functionality.<br>

Once V0.6 is released, I'll be working on V0.7 which will be based on getting the IDE fully working and creating a project manager application written in JAXBase with the ability to compile the project into an APP.  The App will run in the JAXBase IDE or by using the associated JAXGRT.exe (JAXBase GUI Run Time) program.  Of course, the JAXBase APP file will not be compatible with any other XBase version.<br>

Version 0.7 will probably be ready around the September, and Version 0.8 in Q1 of 2027.  However, Version 1.0 is not expected before Q2 of 2028 if I'm still working on it by myself.  I've been numbering the versions based on my perceived "percent doneness".  As you should know, the last 20% takes a lot more effort thatn the first 80%.<br>

I'd really like V1.0 to be a fairly polished and complete release with complete language documentation, but Version 0.8 should do quite well for testing and development.<br><br>

### February 27, 2026

**_Conversion Status_**<br>
The conversion is going better than I expected.  I have converted most of the visual classes, that were already working in WinForms to Avalonia, and I am now working on Menus, Toolbars, and Grid.  The grid class will be very light on functionality in V0.6 as there is a lot of things I have to learn about databinding and UI manipulation.  For V0.6, the grid will be able to accept an array as RecordSourceType 5 and be read only.<br>

Barcode, Video, Sound, Container, and PageFrame classes will make make their first appearances in V0.7, while the non-visual classes will have to wait for V0.8, or later.<br>

**_New AI Commands_**<br>
I've decided I'm going to read up on AI APIs and create basic documentation for a new JAXBase class to be used to write agents.  This class will begin to appear in V0.8 and be fully fleshed out for the Version 1.0 release.<br>

There will be some added safety features which will place limits on any AI command.  By default, the AI can read the local folder and its contents, and you will have to explicitly define access for anything beyond that.  The command **SET AIAGENT** will need to to be set **_ON_** in order for API commands to work.  That command is the flag to place the limits on commands that access/alter data by placing limits on commands and classes that access or alter data available to your workstation.  That will include your local and network files, backend SQL databases, applications, etc.<br>

The JAXBase AI class will do little more than create a connection and provide the ability to communicate with an AI that supports the OpenAI API (Such as Grok, ChatGPT, etc).  A very basic agent example will be included in the Version 1.0 Examples folder.<br>

**_Text Version_**<br>
I've dug up the information on how to convert Avalonia output to a Text User Interface (TUI) using Consolonia framework, which uses the exact same commands as Avalonia.  That means I'll likely have to learn some more C# concepts about projects, creating libraries, and other such things.  The Text UI will be primarily targeting Linux installs without a GUI.<br>  In the GUI version, you will have he ability to open up a console window which can be used to view the Avalonia form in a TUI.<br><br>


### February 20, 2026
I'm on day 5 of converting WinForms to Avalonia and while progress from the outside would appear meager, I'm excited.  I've got the Form class squared away for SHOWWINDOW=2 so that a proper window is created.  I also have label and textbox classes converted to the point of looking like they work.<br>

However, I decided to ask Super Grok about making a window in a window and ended up with creating a desktop IDE with command box (There's Grok story there). Today, the basic IDE is ready to tie into the system and seems to act like a VFP user would expect.  And on top of all that, the windows can now accept freeform text output from the ? and ?? commands.  Technically, that means the @ commands could go back into the language, but they are so last century!<br>

Once the IDE is put in, I expect most of the remaining WinForm classes to take at least a day apiece as I've only got less than 3 hours on most days to work on the project.   That's going to probably push release of V0.6 to the end of April, but it will be well worth the extra wait because it will be ready to port to Linux.<br><br>

### February 14, 2026
Purchased Grok Pro subscription and now need to learn how to talk to Grok about converting code.  I'm getting an idea, but Grok has been having memory lapses, and I'm not sure if I'm giving incomplete instructions or that Super Grok isn't so super.  Also, while Grok seems to have far fewer hallucinations than a few other AIs, when it hits, it's usually in a bad place that takes some time to untangle.  I'm hoping Grok won't force me to try out Claude.<br>

The first task we undertook was replacing the command window.  I went with the dark them but will eventually want to give people the choice on themes.  I'd like to include that in 1.0 but if not, then 2.0 will.  The command window project took about 3 hours longer than it should, partly because I had no clue about the Avalonia framework and was constantly asking the wrong questions.  Once I stopped and had Grok explain a little bit of what is and isn't, I was able to complete it fairly quickly.<br>

My next task is to talk to Grok about the objections of the flat layout of my project.  I expect there's a lot I don't understand about modern C# development, and really haven't wanted to assume anything.  Once that's straightened out, I'll likely move forward with Form, TextBox, and Label class conversion.<br><br>


### February 11, 2026
I had planned on dropping Version 0.6 in the March 31 to April 15 timeframe, but I've decided that it's best to drop an attempt at a cross-platform project rather than dropping a WinForm project and update later.  I've decided on Avalonia and will be converting all visual classes and components before dropping the code to GitHub.  I'll leave another update here once I've got a new timeline figured out.<br>

One note: the new lexer is on hold, as I've got things working pretty well with the old one.  I'll likely wait until V2 before I worry about it.<br><br>


### January 20, 2026
I've begun working on grids.  Unfortunately, the grid is going to be different from other legacy systems at the column level due to .Net incompatibilities.  There are no "textbox" or "header" objects.

However, the direction I'm taking should be fairly easily implemented for Version 2, and I think easier to make the grid work in code.  JAXBase has a _RecordSourceType 5 - Array_ setting, and I'm working very hard to simplify support a data source.  My plan is that the datasource information does not update the grid until you send a value to RecordSourceType.  Further, a RecordSourceType of -1 means _No Data_ and safely disconnects the data source and clears the grid.<br><br>


### January 8, 2026
My lexer was designed to shortcut some logic and simplify things.  I now realize it won't handle certain expressions in certain commands, and there is no way around this except to create a proper lexer.  Further, I realized I've got all of my keywords set up as optional, so the following code will pass the compile stage.

`IF`<br>
`    SCAN FOR`<br>
`    ENDSCAN`<br>
`    FOR`<br>
`    ENDFOR`<br>
`ENDIF`<br>

Some commands require certain keywords to show up.  Further, if a keyword is found, then any expression that is associated with it must be there.<br>

**Update January 9, 2026**<br>
I've got a good start on the new Lexer but realized with a small tweak I could get my current code compiled correctly using the old one.  I'm still working on the new Lexer, but I'm not in a rush unless I hit a roadblock.  Likely have the new Lexer done in a couple of weeks.<br><br>


### January 7, 2026
- Starting on Version 0.6 which will be released on GitHub.
- Ferreting out logic errors in Array and Object handling is nearly complete.
- Continuing to work on the Bootstrap Form Editor.
- Cleaning up logging and console output.
<br>

### December 28
- Debugger form shows and shows the current line being executed
  * Visual issues appear to be fixed
  * F6 (Step) and F8 (Step into) simply call the next line of code
    * Watch variables are not yet being displayed
- Pass by reference has been figured out and moving forward with implementation
- Have started the bootstrap form editor which will make SCX files and compile them
  * Formset, pageframe, container, sound, video, and several other classes have to wait for the official form editor
  * Cannot put non-visual classes on the form until the official form editor is released
- Strong typing has been added (e.g. _PUBLIC gFormNumber as Integer_)

<br>

### December 15, 2025
- Currently working on getting Version 0.5 mapped out.
- the GitHub issues section is now live and will be added to as time permits.
- PDF documentation updates are paused until Version 1.0 is released.  Use the Wiki for current information.
- The rest of the year will be spent adding to the documentation and planning out next steps
- Version 0.6 is the first open-source version and will be dependent on getting the following done:
  * All visual classes and most other non-web related classes must be unit tested
  * Must be able to display a barcode on a form
  * Must be able to play a sound clip
  * Must have a basic table editor written in JAXCode
  * Must have a basic form editor written in JAXCode
  * The TCP class must be unit tested

<br>

### December 4, 2025
The wiki is pretty much equivalent to the most recent PDF, and I've dropped PDF documentation updates.  The wiki is just too flexible and doesn't lag like Word does after I crossed over the 500-page mark.  I'll eventually make the wiki available in an off-line format.  The rest of the year will be spent adding to the documentation and planning out next steps.  While I hope to see Version 0.6 out by the end of March, I'm not going to rush it.  Version 6 must have the following:
  * All visual classes and most non-web classes must be unit tested
  * Must be able to display a barcode on a form
  * Must be able to play a sound clip
  * Must have a functional table editor
  * Must have a basic form editor
  * The TCP class must be unit tested

<br>

### November 28, 2025
Converting documentation is progressing and version 0.5 in nearing completion.  Most classes work, but are still in development, but many are ready for unit testing.  I spent some time with GROK, and I am implementing READ EVENTS and ON KEY LABEL earlier than planned.  One new feature is the ability to offer unlimited READ EVENTS.

The project has been updated to .NET 9 and I've just download ZXING for barcode support.

<br>

### November 22, 2025
I started the wiki today, and I'll be spending a lot of time over the holiday season transferring my language Programming Guide over.  I'm going to try to keep the two synced up, but if push comes to shove, the wiki will likely win as it's just a lot easier.

<br>

### November 21, 2025
The classes have been upgraded to return **_int_** values where ever practical (0 for success, -1 for error).  I'm still debugging the code, but I'm down to one known bug that I'm going to wait on until after Thanksgiving.  The test form is working well, but when I hit a button, it seems to execute twice.  I expect the problem involves my changes to base class and user code execution.  I had other plans, but it makes more sense to use DODEFAULT if you want to have base class events to do execute rather than have them "also execute".

Additionally, I'm finally working on altering/adding code to the class system that will allow inheritance.  Up until this point I've been concentrating on base classes and have not put any thought into inheritance, but it's time, and I'm having a hard time believing that it's less complicated than I expected.

<br>

### November 7, 2025
I needed a few more Grok sessions to help me figure out some finer points to subclassing in C#.  It's a bit more complex than VFP and I got frustrated the first couple of times I tried it.  Grok pointed out my confusion and it's making a lot more sense.

<br>

### November 6, 2025
I definitely should have done this sooner!  I've created XBase_Class parent class.  Then I subclassed XBase_Class_Visual and XBase_Class_TCPClient which are the basis for form and web controls.  That leaves a few miscellaneous classes that will likely just subclass from the parent.  I can't believe how much code I got rid of and how many classes I've gotten to the point of being ready to test.  In less than a week, I lowered the line count and have the visual and web classes within a stone's throw of unit testing.

<br>

### November 1. 2025
I've been making the classes as stand-alone code that fit an interface.  I knew I'd have to start figuring out sub-classing in C# at some point, but wasn't really ready until I had FORM, COMMANDBUTTON, LABEL, and TEXTBOX working.  I decided to try out Grok and in about an hour I felt like I had a grip on things.

<br>

### September 30, 2025
Spent a few days debugging the table logic after making a few changes and created some additional PRGs for testing.  Most of the issues were in the league of "DOH!" and easily correctable.  The index logic has yet to show any signs of failing, and I'm going to have to say I'm pretty proud of that.  That was a intense month.  

I was thinking hard, coding hard, and playing hard (Go ahead and watch Outland with Sean Connery, you'll enjoy it).

**More history in the coming days**