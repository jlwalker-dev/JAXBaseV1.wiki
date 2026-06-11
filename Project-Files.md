# Under Construction

A project file is a DBF table with the following fields:<br>

### JAXBase PJX File
Field | Type | Width | Description
 -- | -- | -- | --
Name       | Memo      |    |The filename or path of the file/component in the project (relative to HomeDir or absolute). For project-level records, it may hold the project name or other identifiers. This is the primary "display name" in the Project Manager.
Type       | Character | 1  |Single-character code identifying the file type.<br><br>Common values:<br> 'A' (Audio)<br>'B' (_Future: [[block memo]] file_)<br>'C' (Program/PRG)<br>'D' (_Future: Database/DBC_)<br>'E' (Video)<br>'I' (Image)<br>'J' (_Future: JSON file_)<br>'K' (Form/SCX)<br>'L' (Label/LBX)<br>'M' (Menu/MNX)<br>'O' (Other/Unknown)<br>'P' (Project)<br>'Q' (Query)<br>'R' (Report/FRX)<br>'T' (DBF Table)<br>'V' (Class/VCX)<br>'W' (Memo)<br>'X' (IDX)<br>'Y' (_Future: CDX_)
FileID     | Numeric   | 12 |Unique identifier for the object/file within the project (often auto-incremented or used for internal referencing.  Also acts as a timestamp as the code is based on date/time.
HomeDir    | Memo      |    |The project's home directory (base path). All relative paths in the project are resolved against this. Very important for portable projects.
Exclude    | Logical   |    |.T. if the file should be excluded from the final build (e.g., files not needed in runtime EXE). Controls what gets compiled/bundled.
MainPrg    | Logical   |    |.T. if this is the main program (startup PRG). Only one should be set; VFP uses this to determine the entry point for the application.
Version    | Numeric   | 8  |Object revision level or version number for the item. Used for tracking changes in components.
DevInfo    | Memo      |    |Developer-specific information or custom metadata for the file/item.
Symbols    | Memo      |    |Symbol table or exported symbols information (used during linking/build).
MD5Source  | Character | 16 |Checksum of source code.  Used to detect any change in the source.  If it does not match, the code is automatically recompiled.
MD5Object  | Character | 16 |Checksum of object code.  Used to detect any change in the compiled code.  If it does not match, the code is automatically recompiled.
CPID      | Numeric    | 5  |Code Page ID (for character set/encoding handling of the file).
Comments  | Memo       |    |Free-text comments/description for the file or project. Visible in Project Manager details.
User      | Memo       |    |User-defined or custom data field (flexible for extensions).

