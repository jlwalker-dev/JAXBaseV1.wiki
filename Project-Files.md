# Under Construction

A project file is a DBF table with the following fields:

Field | Type | Width | Description
 -- | -- | -- | --
Name      | Memo      |    |The filename or path of the file/component in the project (relative to HomeDir or absolute). For project-level records, it may hold the project name or other identifiers. This is the primary "display name" in the Project Manager.
Type      | Character | 1  |Single-character code identifying the file type. Common values: 'P' (Project), 'C' (Program/PRG), 'V' (Class/VCX), 'K' (Form/SCX), 'R' (Report/FRX), 'B' (Label/LBX), 'M' (Menu/MNX), 'Q' (Query), 'D' (Database/DBC), 'O' (Other), etc. Critical for how VFP treats the item during build/exclude/etc.
ID        | Numeric   | 10 |Unique identifier for the object/file within the project (often auto-incremented or used for internal referencing, e.g., in dependencies or SCC).
TimeStamp | Numeric   | 10 |Timestamp (usually in VFP's internal date/time numeric format, like Julian or seconds since a base) indicating when the file was last modified or added to the project. Used for freshness checks during rebuilds.
OutFile   | Memo      |    |Output filename (e.g., the target .APP, .EXE, or DLL name for the build). Primarily for the project record itself.
HomeDir   | Memo      |    |The project's home directory (base path). All relative paths in the project are resolved against this. Very important for portable projects.
Exclude   | Logical   |    |.T. if the file should be excluded from the final build (e.g., source files not needed in runtime EXE, or data files). Controls what gets compiled/bundled.
MainPrg   | Logical   |    |.T. if this is the main program (startup PRG). Only one should be set; VFP uses this to determine the entry point for the application.
SaveCode  | Logical   |    |Controls whether compiled code (e.g., .FXP) is saved with the project or regenerated on build. Related to build options.
Debug     | Logical   |    |.T. enables debug information in the build (symbols, etc.). Affects the generated EXE/APP for debugging.
Encrypt   | Logical   |    |.T. to encrypt the built application (older VFP encryption). Rarely used in modern contexts.
NoLogo    | Logical   |    |.T. suppresses the VFP logo/splash screen on application startup.
CmntStyle | Numeric   | 1  |Comment style or formatting option (numeric code) for project comments or build output.
ObjeRev   | Numeric   | 5  |Object revision level or version number for the item. Used for tracking changes in components.
DevInfo   | Memo      |    |Developer-specific information or custom metadata for the file/item.
Symbols   | Memo      |    |Symbol table or exported symbols information (used during linking/build).
Object    | Memo      |    |Binary or serialized object data (less common in PJX; more typical in SCX/VCX).
ChkVal    | Numeric   | 6  |Checksum/validation value for integrity or change detection.
CPID      | Numeric   | 5  |Code Page ID (for character set/encoding handling of the file).
OSType    | Character | 4  |Operating system identifier (e.g., "WIN " for Windows).
OSCreator | Character | 4  |OS creator code (Mac legacy or similar; often blank in Windows VFP).
Comments  | Memo      |    |Free-text comments/description for the file or project. Visible in Project Manager details.
Reserved1 | Memo      |    |Reserved for future use or internal VFP data.
Reserved2 | Memo      |    |Another reserved field.
SCCData   | Memo      |    |Source Code Control (SCC) integration data (e.g., provider-specific info for Visual SourceSafe, Git hooks via third-party, etc.). Clearing this can "detach" from SCC.
Local     | Logical   |    |.T. indicates a local (non-SCC) file or project setting.
Key       | Character | 32 |Encryption key or unique project key (used with Encrypt flag).
User      | Memo      |    |User-defined or custom data field (flexible for extensions).

