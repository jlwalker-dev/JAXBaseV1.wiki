DODEFAULT<br>

### Abbreviation
DODEF<br><br>

### Remarks
Executes the method's default behavior.<br><br>

### Note
JAXBase is a fully object-oriented language with full inheritance.  DODEFAULT will execute the default behavior underlying the object's method.<br>

If you wish to pass parameters to the underlying method, use the [[DODEFAULT()]] function.<br>

**WARNING:** Unlike other languages, the underlying code is never executed if there is executable code in the method.  For instance, if you place code into the _REFRESH_ method of a form, unless you also include **DODEFAULT** or **DODEFAULT()**, the form will never refresh.<br><br>

### See Also
[[DODEFAULT()]] Function<br>
[[NODEFAULT]] Command<br>
[[:: Scope operator]]<br>
