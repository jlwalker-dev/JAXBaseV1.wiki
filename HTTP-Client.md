### Status
Under developement

<br><br><br>

# JAXBase Developer Documentation - HTTPClient
**Version:** 0.5<br>

## Overview

The HTTPClient object provides modern asynchronous HTTP operations for JAXBase applications. It supports GET, POST, PUT, PATCH, DELETE, HEAD and full configuration for cookies, authentication, redirects, and JSON handling using Newtonsoft.Json.<br>

<br>

## Creating the HTTPClient Object

http = new httpclient("myhttp")
http.postinit()
This creates a new HTTPClient instance named "myhttp". Always call postinit() after creation.

<br>

## Important Properties

http.baseurl = "https://api.example.com"
http.usehttps = true
http.timeoutseconds = 60
http.allowautoredirect = true
http.maxredirects = 10
http.useragent = "MyJAXBaseApp/1.0"
http.authtype = "Basic"
http.username = "user"
http.password = "pass"
http.authtype = "Bearer"
http.bearertoken = "eyJ..."
http.usecookies = true
http.usejsonpatch = false
http.retrycount = 2
http.maxpatchsizebytes = 2097152   // 2 MB warning limit

<br>

## Making Requests

result = http.getasync("https://api.example.com/users")
result = http.getasync("/users")          // uses baseurl if set
result = http.postasync("/users", userObject)
result = http.putasync("/users/123", updateObject)
result = http.patchasync("/users/123", partialUpdate)
result = http.deleteasync("/users/123")
result = http.headasync("/users/123")
For full control:
request = new xbase_httprequest()
request.method = "POST"
request.url = "/users"
request.content = dataObject
result = http.sendasync(request)

<br>

## Working with the Response Object

if result.issuccessstatuscode then
print "Status: " + result.statuscode + " " + result.reasonphrase
data = result.deserializejson()          // returns object
userid = data.id
username = data.name
end if
rawtext = result.content                 // raw JSON string
headers = result.headers                 // dictionary of headers

<br>

## JSON Examples

// Sending an object (automatically serialized)
user = new object()
user.name = "John Doe"
user.email = "john@example.com"
result = http.postasync("/users", user)
// Receiving and deserializing
result = http.getasync("/users/123")
user = result.deserializejson()
print user.name

<br>

## Using Cookies

http.usecookies = true
result = http.getasync("https://site.com/login")
// Cookies are automatically stored and sent on future requests

## PATCH Examples

http.usejsonpatch = false                    // simple partial update
partial = new object()
partial.status = "active"
result = http.patchasync("/item/5", partial)
http.usejsonpatch = true                     // RFC 6902 JSON Patch
patchops = new array()
patchops.add( { "op": "replace", "path": "/status", "value": "active" } )
result = http.patchasync("/item/5", patchops)

<br>

## Checking History and Status

print http.status
print http.statusmessage
print http.lasturl
for each entry in http.history
print entry.datevisited + " " + entry.url + " " + entry.status
next

<br>

## Full Example Script

http = new httpclient("api")
http.baseurl = "https://jsonplaceholder.typicode.com"
http.timeoutseconds = 30
http.retrycount = 1
http.postinit()
result = http.getasync("/posts/1")
if result.issuccessstatuscode then
post = result.deserializejson()
print "Title: " + post.title
print "Body: " + post.body
else
print "Error: " + result.statuscode + " " + result.reasonphrase
end if
http.dispose()

<br>

### Best Practices

1. Create one HTTPClient instance and reuse it instead of creating new ones for every call.
1. Always call dispose() when finished.
1. Use baseurl for cleaner code when working with one API.
1. Set retrycount to 1-3 for better reliability on unstable networks.
1. Check issuccessstatuscode before using response content.
1. For large PATCH operations, set maxpatchsizebytes to get warnings.



<br>

### Error Handling

Wrap calls in try/catch blocks:<br>

	try
		result = http.getasync(url)
	
		if result.aerror[0]>0
			* Perform class specific error handling
		endif
	catch to olErr
		print "HTTP Error: " + olErr.Message
	endtry

