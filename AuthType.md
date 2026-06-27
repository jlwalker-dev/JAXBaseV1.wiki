Indicates the type of authentication to use when connecting to a SQL engine (default is 1).<br>

Types of security supported.<br>

Value | Type | Description
 -- | -- | -- 
0 | None | Used on a high trust network (typically reserved for an air-gapped and physically secure network, or an open test environment).
1 | OS | Windows or Linux OS authentication<br>Linux/MySQL uses PAM authentication and requires server side changes in order to use it.
2 | Password | User & password authentication via connection properties
3 | Certificate | Uses client-side SSL Certificate
<br>

### See Also
[[SQL]] class<br>

