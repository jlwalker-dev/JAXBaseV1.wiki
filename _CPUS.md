The _CPUS array contains CPU objects that provide information regarding the computer running JAXBase.  This object is initialized at startup and remains static for the duration of the session.<br>

Property | Data Type | Description
-- | -- | --
CPUID | Numeric | CPU number (1   – x)
CPUName | Character | Name of CPU
CoreCount | Numeric | Number of   cores reported by the OS
LogicalCores | Numeric | Number of   logical cores reported by the OS
ClockSpeed | Numeric | Clock speed   reported by the OS

### Note
The _CPU environment array objects are read only.


### See Also
[[CPU]]<br>
[[Environment Objects and Arrays]]