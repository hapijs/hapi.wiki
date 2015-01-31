The information below is references from the official Hapi.js [website](http://hapijs.com/). The purpose of this wiki page is to show how to install Hapi and make a sample server.

1) Start by creating a package.json with...

```Bash
npm init
```

2) Install hapi and save it to your `package.json` dependencies: 

```Bash
npm install hapi --save
```

3) Create an `index.js` file with the following contents: 

```Javascript
var Hapi = require('hapi');

// Create a server with a host and port
var server = new Hapi.Server();
server.connection({
  host: 'localhost',
  port: 8000
});

// Add a route
server.route({
  method: 'GET',
  path: '/hello',
  handler: function (request, reply) {
    reply("Hello, World!");
  }
});

// Server the server
server.start();
```

4) Launch the application by running `node .` and point your browser to *localhost:8000/hello* 

Every major component of the `index.js` file shown above is summarized in the Getting Started section as a series of *sub-pages*. These pages consist of Creating a Server, adding routes and plugins. 