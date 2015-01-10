The WebService class is a generic class created to allow simple extension and to create custom WebServices. All child classes inherit it's properties and functions.

## Properties
| Name | Description|
|------|------------|
|ctx   | Reference to the calling [[HttpContext]], used for getting and sending data to the user. Most used properties of HttpContext are the [[HttpResponse]] and the [[HttpRequest]]. |