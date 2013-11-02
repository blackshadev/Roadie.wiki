Junction allows you to use JavaScript as a server side languages. You can store .js files in the specified "dynamic file folder" which is default "cgi-bin". Functions and variables used are local to that file only. The files are executes which each their own sandbox.

## Serverside functions
Junction has some build-in functions which are present in the global scope of each ServerSide file.
### General Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
|`print(out);`| Adds the given data to the output content, generally this will be a string or something which can be casted to a string | `print("<h1>Output</h1><br /> Show this");` |
| `require(module);` | Requires a file. This is a straight reference to [NodeJs Require](http://nodejs.org/api/globals.html#globals_require) | `var fs = require("fs");` |
| `setCookie(key, val, args, flags)` | Sets a cookie with the given key and value, both strings. The args argument is an object with key value pairs, and the flags is an array with the enabled flags. The function returns the cookie as object whch can be altered until the response is send | `var cookie = setCookie("session_id","10122");` |

### Response Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
|`setHeader(key, val);` | Sets a header in the response with the given key and value | `response.setHeader("content-type", "json/text");`|
| `wait();`| Let the script wait before sending, this is implemented like a Semaphore, for every used wait call there must also be an done call before the data gets send back | `response.wait();` |
| `done();`| Subtracts one from the waiting counter, when it hits 0 the page will be send | `response.done();` |
| `send();`| Sends the file before the script is done, The waiting counter still needs to be 0. | `response.send();` |
| `compressResponse(bool);` | Sends the whole response deflated or gZipped, if this is supported by the user-agent | `response.compressResponse(true);` |

### Client Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
| `headers()` | Get the headers send tot he server from the user | `var headers = client.headers(); ` |
| `method()` | Get the method used by the user to send the data (GET, POST, ect.) | `if(client.method() === "POST") ` |
| `data()` | Get the data sent by the user (if any). (reminder: the url query from the GET request is not data. Their for with most GET requests the data object is empty) | `var data= client.data(); ` |
| `query()` | Get the search query used by the user in the url (http://.../page.js?id=x..)| `var query= client.query(); ` |
| `cookies()` | Get the cookies sent from the user, they are stored as key value pair | `var cookies = client.cookies(); ` |
| `all()` | Get the all the data the client sent to us, it stores everything above in one object with their keys corresponding to the method | `var allHeaders = client.all(); ` |


