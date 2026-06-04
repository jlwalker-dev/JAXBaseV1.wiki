_MONITORS is an array of MONITOR objects which provide information on connected monitors reported by the operating system.  Each monitor is represented by an element in a 1D array.<br>

<br>

### Notes
See the [[MONITOR]] class for more information regarding the available properties.<br>

Each element is updated when a change to the monitor properties it represents is detected.<br>

If the operating system alters the number of available monitors, the following will happen:
  * If the number of monitors increases, the new monitors will be available in the _Monitors system variable
  * If the number decreases, entries that no longer reference a device will return 0 for _Monitor_ and false (.F.) for _Primary_, while other properties will raise a system error<br>

<br>

### See Also
[[_Screen]] system variable<br>
[[_JAX]] system variable<br>
[[MONITOR]] class<br>
[[SCREEN]] class<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>
[[Environment Objects and Arrays]]