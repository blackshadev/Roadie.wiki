## ServerSide JS
Junction allows you to use JavaScript as a server side languages. You can store .js files in the specified "dynamic file folder" which is default "cgi-bin". Functions and variables used are local to that file only. The files are executes which each their own sandbox.

## Serverside functions
Junction has some build-in functions which are present in the global scope of each ServerSide file.
### General Functions
| Function | Description | Invocation |
|:---------|:------------|:-----------|
|`print(...);`| Adds the given data to the output content, generally this will be a string or something which can be casted to a string | `print("<h1>Output</h1><br /> Show this");` |
| `require(...);` | Requires a file. This is a straight reference to [NodeJs Require](http://nodejs.org/api/globals.html#globals_require) | `require("fs");` |
| `setCookie(key, val, args, flags)` | Sets a cookie with the given key and value, both strings. The args argument is an object with key value pairs, and the flags is an array with the enabled flags. The function returns the cookie as object whch can be altered until the response is send | ```javascript
var cookie = setCookie("session_id","10122");
cookie.setLifeTime("1day");``` |
