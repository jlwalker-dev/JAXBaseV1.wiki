## Current Status - February 10, 2026
I plan on dropping Version 0.6 in the March 31 to April 15 timeframe, with caveats.
  * It is not even close to Linux compatible - that's going to be attempted in Version 0.8
  * A lot of control properties are not yet tied in beyond the basics needed to make them work - slated for V1.0
  * V0.8 will be moving to a cross-platform UI.  At this time, Avalonia is the expected target UI.

Once Version 0.6 drops, I plan on beginning a small social media campaign to attract interest.<br>

If you want to be part of this project, I will absolutely consider it once V0.6 drops.<br>
However, I'm still in the "it's my project" mindset (sorry).  I expect to be over that once I've got it converted for testing on Linux.<br>

Oh, and only if someone takes the time to teach me the finer points of creating an open-source GitHub repository and dealing with multiple developers.  You see, I've been a one-man-band for almost my entire career and never really had to learn how to play with others.<br>

I would love to hear from Linux C#.net developers; for advice if nothing else (don't all rush in at once 🤣).<br>
Post V1.0 release: I want to create a text-only branch for Linux so that it works for non-GUI systems.<br>

I'm in the very early stages of planning out Version 2.0 using C++ and the QT framework.  It will be aimed at Windows, Linux, and maybe Mac for development. There will likely be a runtime-only creation tool for Android (and maybe iOS).<br>

I say _maybe_ on the Apple products because, as I've read so far, it would likely require additional Apple-only properties added to the controls.  I'm really against that requirement.  If I'm wrong, please, someone speak up and correct me.<br>

Final note: the new lexer is on hold as I've got things working pretty well.  I'll likely wait until V2 before I worry about it.<br><br>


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