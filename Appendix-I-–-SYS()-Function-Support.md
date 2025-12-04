The SYS() function in Visual FoxPro plays a vital role in many applications and to help VFP users migrate over to JAXBase, SYS.PRG in the Examples folder can be added to a project to provide support for the following SYS() functions.


SYS() Function | Description | JAXBase Alternative
-- | -- | --
SYS(1) | Machine name   and user ID | _Environment.MachID +" #   "+ _Environment.UserID
SYS(2) | Seconds since   Midnight | SECONDS()
SYS(3) | Legal   filename | SYSID()
SYS(5) | Default drive   or volume | JUSTDRIVE(SET("default"))
SYS(6) | Current   printer device |  
SYS(12) | Available   memory in bytes | _Environment.MemoryFree
SYS(13) | Printer   status |  
SYS(14) | Index   Expression |  
SYS(16) | Executing   file name |  
SYS(17) | Processor in   use | _CPUS[0].CPUName
SYS(18) | Current   control |  
SYS(21) | Controlling   index number | _Table.ControllingIDX
SYS(22) | Controlling   tag or IDX Name | _Table.Indexes[_Table.ControllingIDX].Name
SYS(100) | Console   Setting | SET("CONSOLE")
SYS(102) | Device   setting |  
SYS(103) | Talk Setting | SET("TALK")
SYS(1037) | Printer page   setup |  
SYS(1500) | Activate a   menu item | Menu class   Activate method
SYS(2000) | File name   wildcard match |  
SYS(2001) | Set command   status |  
SYS(2002) | Insertion   point |  
SYS(2003) | Current   Directory | SET("DEFAULT")   or _Jax.DefaultFolder
SYS(2004) | Starting   directory | _Jax.Path or   _JAXHome variable
SYS(2005) | Current   resource file |  
SYS(2007) | Checksum   value | JAXBase   supports three different checksum functions for values: CRC32() and MD5()
SYS(2015) | Unique   procedure name |  
SYS(2017) | Checksum of   current record | Use MD5Rec()   for the current record's checksum
SYS(2018) | Error message   parameter |  
SYS(2019) | Config file   name and location |  
SYS(2020) | Default disk   free space |  
SYS(2021) | Filtered   index expression |  
SYS(2023) | Temporary   path | _JAXTemp   variable
SYS(2024) | Detect Report   Cancellation | Printer class   Status property="Canceled"
SYS(2029) | Table Type | _TABLE.HeaderByte
SYS(2040) | Detect report   status | Printer class   Status property
SYS(2300) | Add or remove   code page | _Version 2.0 feature_
SYS(2450) | App path   search order | _JAX.PathList
SYS(2910) | Set or return   number of dropdown items to display | ComboBox   MaxItems property
