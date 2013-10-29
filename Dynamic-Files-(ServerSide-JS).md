## ServerSide JS
Junction allows you to use JavaScript as a server side languages. You can store .js files in the specified "dynamic file folder" which is default "cgi-bin". Functions and variables used are local to that file only. The files are executes which each their own sandbox.

## Serverside functions
Junction has some build-in functions which are present in the global scope of each ServerSide file.
### General Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
|`print(out);`| Adds the given data to the output content, generally this will be a string or something which can be casted to a string | `print("<h1>Output</h1><br /> Show this");` |
| `require(module);` | Requires a file. This is a straight reference to [NodeJs Require](http://nodejs.org/api/globals.html#globals_require) | `var fs = require("fs");` |
| `setCookie(key, val, args, flags)` | Sets a cookie with the given key and value, both strings. The args argument is an object with key value pairs, and the flags is an array with the enabled flags. The function returns the cookie as object whch can be altered until the response is send | `var cookie = setCookie("session_id","10122");` |
|`getClientHeaders();`| Returns the clientHeaders as object | `var cHeaders = getClientHeaders();` |
|`setHeader(key, val);` | Sets a header in the response with the given key and value | `setHeader("content-type", "json/text");`|

### Response Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
| `wait();`| Let the script wait before sending, this is implemented like a Semaphore, for every used wait call there must also be an done call before the data gets send back | `wait();` |
| `done();`| Subtracts one from the waiting counter, when it hits 0 the page will be send | `done();` |
| `send();`| Sends the file before the script is done, The waiting counter still needs to be 0. | `send();` |
| `compressResponse(bool);` | Sends the whole response deflated or gZipped, if this is supported by the user-agent | `compressResponse(true);` |