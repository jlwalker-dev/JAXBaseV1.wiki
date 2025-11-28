SET NAMING TO [NATURAL | LOWER | UPPPER | PROPER] [ALL]


Remarks
When a JAXBase command that contains a database, or table name is executed, SET NAMING will alter the name to fit the requested setting.


Parameters
NATURAL
Makes no changes (default).

LOWER
Filenames are set to lower case.

UPPER
File names are set to upper case.

PROPER
File names are set to proper case.  The first letter is upper case and any letter following a dash, underscore, or space are also set to upper case.

ALL - Version 1.0
Fix case of paths that are not recognized system paths.  Examples would be the paths loaded and verified at runtime initiation, such as those paths found in the Environment Variables (_JAXWork, _JAXTemp, _JAXFolder) and verified paths defined in various Environment objects and arrays.


Notes
Omitting a parameter sets file and folder naming to NATURAL.

When you SET NAMING, omitting the parameter ALL will set folder references back to NATURAL.

While Windows is not case specific with file names and paths, Linux and other operating systems are.  Using the SET NAMING can make it easier to move between operating systems as it allows you to avoid case mistakes on folders, files, and tables that are created by the application.

