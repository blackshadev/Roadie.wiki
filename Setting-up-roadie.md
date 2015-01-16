Setting up roadie is done with a small nodeJs script. In the future this will be made possible with one command and a config file, but for now this does the trick and this allows for more control over the server.

Below a small example for a standard Http Server. Followed by a exmaple for Https
```javascript
var $r = require("roadie");

// Accepts file names with routes and json object with routes.
// All routes are prefixed the HTTP verb (defaults to all).
// The route itsef can contain a wildcard (*) and parameters ({paramName})
var routes = ["routing.json", { "[GET,POST]/statics/*" : "static.js" }]

// HTTP server
var server = new $r.Server({port: 8080, webserviceDir: "webservices/", root: __dirname  });
// Create a config server to allow reloading via a config part instead of restarting the server
var config = new $r.ConfigServer(server, { port: 4242 });

// Add the routes
server.addRoutes(routes);

console.log("Go to http://localhost:8080/test/{anything}/ or http://localhost:8080/statics/test.html");
// Start both servers
server.start();
config.start();

```

Https
```javascript
var $r = require("roadie");
var fs = require("fs");

// Accepts file names with routes and json object with routes.
// All routes are prefixed the HTTP verb (defaults to all).
// The route itsef can contain a wildcard (*) and parameters ({paramName})
var routes = ["routing.json", { "[GET,POST]/statics/*" : "static.js" }]

// HTTPS server
var server = new $r.Server({
        port: 8080, root: "./webservices/",
        useHttps: true,
        tlsOptions: {
            // For all options see http://nodejs.org/api/tls.html#tls_tls_createserver_options_secureconnectionlistener
            key : fs.readFileSync("./ssl/server.key"),
            cert: fs.readFileSync("./ssl/server.crt")
        }
    });
// Create a config server to allow reloading via a config part instead of restarting the server
var config = new $r.ConfigServer(server, { port: 4242 });

// Add the routes
server.addRoutes(routes);

console.log("Go to https://localhost:8080/test/{anything}/ or https://localhost:8080/statics/test.html");
// Start both servers
server.start();
config.start();
```