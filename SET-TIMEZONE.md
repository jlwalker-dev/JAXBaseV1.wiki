SET TIMEZONE OF var1 [, var2 [, var3...]] TO cZone<br>

### Remarks
Sets a ZTIME variable's time zone.<br><br>

### Parameters
**OF var1 [, var2 [, var3...]]**<br>
List of variables to set.  If a variable is defined as a protected ZTIME variable (example: LOCAL gzNYC AS TZONE), then the time zone offset is set accordingly.  If the variable is not already set as a protected ZTIME variable, it will be set at the current date and time for the specified time zone and will not be protected (eg it's data type can be changed).<br>

**TO cZone**<br>
A literal expression of the zone to use or an offset time (example: 00:00 for Greenwich).  Using a zone expression will cause the variable to respect daylight savings changes, while putting in a time offset does not.<br>

The list of time zones used are the NODA Time designations, and can be retrieved individually using the [[NODA()]] function.<br>

The partial list of time designations for the prime meridian timezone (00:00 offset) are:
_Etc/GMT0_<br>
_Etc/Greenwich_<br>
_Etc/UCT_<br>
_Etc/UTC_<br>
_Etc/Universal_<br>
_Etc/Zulu_<br>
_Europe/Belfast_<br>
_Europe/Dublin_<br>

You can use the full name (case insensitive) or a partial, such as _Greenwich_ or _Dublin_, however, if you use GRE (short for Greenwich), you will actually selectr the _America/Grenada (-04:00)_ timezone.  Additionally, some zones, such as _America/Los_Angeles_, have an underscore in the name instead of a space.  If you use **SET TIMEZONE OF gLATime TO LOS ANGELES**, it will still set the gLATime variable to the _America/Los_Angeles_ timezone.<br><br>

### Notes
When defined, a ZTIME variable is set with an offset of 0, which evaluates to GMT or Greenwich time.  Using SET TIMEZONE allows you to set the timezone of a variable to a specific time.  Once set, the variable's zone is protected unless another SET TIMEZONE command is executed against it.<br>

GETTZ() returns a string indicating which timezone was selected while GETOFFSET() returns the time offset string (example: "-07:00") for the designated DateTime.<br>

Note: The GETTZ() offset may change based on the date if the time zone has a daylight savings & standard time setting.<br><br>

### See Also
[[NODA()]] Function<br>
[[GETOFFSET()]] Function<br>
[[GETTZ()]] Function<br>
[[DIMENSION]] Command<br>
[[LOCAL]] Command<br>
[[PRIVATE]] Command<br>
[[PUBLIC]] Command<br>
