SET CONSOLE [cName] [SIZE <nCols>,<nRows>] 
	[IN nMonitor] [AT <nLeft>,<nTop>] [TO [ACTIVE | INACTIVE] [HIDDEN | VISIBLE]] 
	[WITH DEBUG]


Warning: This command departs from normal XBase behavior.
A console in JAXBase is a text-based area which can be resized and affected by various JAXBase commands that work with a console (ex: ?, ??, CLEAR, etc.).

In Version 2.0, a console in a text-based environment (such as a Linux Server) will create a text window to the specified size.

Status
Full implementation slated for Version 2.0

Remarks
Enables or disables the console window and provides control over its size and position.  At startup, the system creates a console window with the name DEFAULT.  This console is set to 80 columns by 25 rows, positioned at the top left of the screen, and is not visible, and set to NODEBUG.   In version 1.0, there is only one named console allowed.

Parameters
cName
If not provided, assumes the DEFAULT console.  In Version 1.0, all names are ignored, and only the DEFAULT console is affected.

SIZE <nCols>,<nRows> - Slated for Version 2.0
Resizes the console window as specified by the numeric column and row parameters.  Initially opens at 80 columns by 25 rows.  Minimum values allowed are 40 columns by 4 rows.  Using 0,0 for SIZE sets the console to the full size of the monitor.

IN nMonitor – Slated for Version 2.0
Places the console in the specified monitor.

AT <nLeft>,<nTop>
Positions the console window on the desktop to the graphical position (in pixels) based on the numeric left and top parameters.  0,0 positions it at the upper left of the desktop.  The left and top values will be converted automatically in a text-based system.  If IN nMonitor is included, confines the position to that monitor, otherwise positions onto the monitor display area.

 
TO [ACTIVE | INACTIVE]  [HIDDEN|VISIBLE]
Comma delimited options to activate or deactivate the named monitor and hide it or make it visible.

WITH DEBUG
Allow debug information to be displayed to this console if DEBUG or TALK settings are set ON.


Example





Note
In the IDE, the default is to create the DEFAULT console at startup is to set it to SIZE 80,26, position it AT 0,0 and set it TO ACTIVE, VISIBLE and WITH DEBUG.

See Also
RELEASE CONSOLE
