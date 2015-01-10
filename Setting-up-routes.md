Routes are given either within the startup script as an object or a string pointing to a file with contains the json of the routes. Below is a general example of routes, these are also present in the example (```npm start```).

The route table consists of key value pairs, where the key is the actual route and the value is the resource it points to. The Http Verbs allowed to that route are prepended to the route between square brackets, separated by comma. The resource is the whole path to that resource relative to the ```root``` given in the roadie Server config.

```json
{
    "[GET]/test/{id}/"    : "test.js:paramExample",
    "[GET]/test/{1}/{2}/" : "test.js:paramExample",
    "[GET]/test/error/"   : "test.js:error",
    "/test/hallo/world/"  : "test.js:halloworld",
    "[GET,PUT]/test/json/": "test.js:getJson",
    "[POST]/test/"        : "test.js:post",
    "[GET]/statics/*.html": "static.js:html"
}
```