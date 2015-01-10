The HttpContext is a wrapper binding both the [[HttpResponse]] class and [[HttpRequest]] class. It also holds properties and function describing the current context.

### Properties
| Name   | Description |
|--------|-------------|
| method  | The Http verb/method used in the Http request (GET, POST, PUT, DELETE) |
| url     | The URL requested by the user |
| request | Reference to an [[HttpRequest]] instance, describing the incoming HTTP request more detailed |
| response| Reference to an [[HttpResponse]] instance, used to prepare and send the HTTP response to the user |
| _foundResource |  The name of the script file holding the WebService bound to the given URL |

### Methods
| Name | Description |
|------|-------------|
| cwd()  | Returns the directory of the server (within the node_module) |
| error(err) | Sends an error back to the user. The err parameter can be a nodeJs error object, a string or an instance of [[HttpError]] |