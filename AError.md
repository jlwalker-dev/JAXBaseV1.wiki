Property | Type | ReadOnly | Description
 -- | -- | -- | --
AError | Array |  | An array holding the errors that have occurred during class method or event execution.

<br>
The array is made up of the following columns

Column | Description
 -- | --
1 | Numeric error value
2 | Numeric line number where error occurred
3 | Message associated with the error
4 | Name of method or event where the error took place

When there are no errors to report, there will be only one row and column one will be zero (0).<br>

The last row of the array always contains the most recent error.<br><br>

The array is cleared when a method is called or an event fires, unless it is part of a string of events.  For instance, during the instantiation of a Form, the events that are fired, in sequece are: LOAD, INIT, and SHOW before returning to the calling code.  The AError array is cleared when the class is initialized and will hold a list of any non-fatal errors that occurred up to the end of the Init event.

All classes, except for the [[Empty]] class, have the AError property.

### See Also
[[Error]]<br>
[[Class Reference]]<br>