ALLTRIM(cExpression, [, nFlags][, cParseChar1 [, cParseChar2 [, ...]]])<br>


### Remarks
Removes leading and trailing characters matching default or provided parameters.<br><br>

### Parameters
**cExpression**<br>
Character or Binary Character expression that is to be trimmed.<br>

nFlags – May be omitted<br>
0 – (default) Case sensitive comparison of parse characters.<br>
1 – Case insensitive comparison of parse characters.<br>
2 – Remove only the first leading and trailing of each parse expression (case sensitive)<br>
3 – Remove only the first leading and trailing of each parse expression (case insensitive)<br>

**cParseChars1 [, cParseChars2 [, ...]]**<br>
Optional parameters specifying one or more-character strings to remove from the beginning and end of cExpression.<br>

### Example
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`SET MEMO WIDTH TO 0	&& Turns off memo width tracking`<br>
>`CLEAR ALL`<br>
>`CLEAR`<br>
>
>`aStr=”aAbBcCHELLO THERE!aABbCc”`<br>
>
>`? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”)`<br>
>`? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,1)`<br>
>`? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,2)`<br>
>`? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,3)`<br>

### Returns
Character<br><br>

### Note
If no parse characters are provided, then both CHR(0) and CHR(32) are assumed.<br><br>

### See Also
[[ALINES()]] Function<br>
[[ATLINE()]] Function<br>
[[MEMLINES()]] Function<br>
[[SET MEMOWIDTH]] Command<br>
[[JAXBase Character Functions]]<br>
