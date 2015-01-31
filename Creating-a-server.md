The most basic server creation is demonstrated below: 

``` Javascript
var Hapi = require('hapi'); // Require the hapi module whence you have ran the "npm install hapi --save" command

var server = new Hapi.Server(); // Create a server object
server.connection({ port: 3000 }); // Add connection. Here we added the port number

// Start the server
server.start(function () {
    console.log('Server running at:', server.info.uri);
});
```

First, we require hapi. Then we create a new hapi server object. After that we add a connection to the server, passing in a port number to listen on. After that, start the server and log that it's running.

When adding the server connection, we can also provide a hostname, IP address, or even a Unix socket file, or Windows named pipe to bind the server to. For more details, see the [API reference](http://hapijs.com/api/#serverconnectionoptions).