## Methods to establish a connection
There are different ways to communicate with a Kaomi Server:

### Manually make REST calls to the server
Use a web browser or another similar mechanism to make low-level HTTP requests to the server endpoint. Although with little overhead, this method can be somewhat clunky.

### Write a self-contained client app
Write an app that hides the REST calls behind a nicer user interface. More comfortable for the end user, but one still has to implement all the low level details and data (de)serialization.

### Write a client app using Kaomi.Client
Kaomi.Client wraps all the HTTP handling and JSON serializing, offering high level methods to simplify development of clients.

## Reference client
At some point (hopefully sooner rather than later) there will be a reference implementation of a Kaomi Client. This will be implementation independent, theoretically usable with all servers, and exposing all functionality.