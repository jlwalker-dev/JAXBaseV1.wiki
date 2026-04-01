<br>
The array property is a 4-column array containing information on errors, in order of occurrence while methods or events executed.<br><br> 

Column | Description
 -- | --
1 | Numeric error value
2 | Numeric line number where error occurred
3 | Message associated with the error
4 | Name of method or event where the error took place

When there are no errors to report, there will be only one row and column one will be zero (0) while all others are set to the value false (.F.).<br>

The last row of the array always contains the most recent error.<br><br>

The array is cleared when a method is called or an event fires, unless it is part of a string of events.  For instance, during the instantiation of a Form, the events that are fired, in sequence are: LOAD, INIT, and SHOW before returning to the calling code.  The AError array is cleared when the class is initialized and will hold a list of any non-fatal errors that occurred up to the end of the last event.

All classes, except for the [[Empty]] class, have the AError property.

### See Also
[[Error]]<br>
[[Class Reference]]<br>