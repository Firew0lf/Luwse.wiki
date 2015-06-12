A basic web server with this library looks like this:
```
require("pathToTheLibrary")
local server = server()
addRoute("/", "some text")
startServer(server)
```
This will start a server on localhost:8080 with only a / page, which will only display "some text" in a web browser.

`require("pathToTheLibrary")` will import the library in your code.

`local server = server()` will create a server object (useless for now)

`addRoute("/", "some text")` will add a page at / with "some text" as text.

`startServer(server)` will start the server `server` and loop on it.