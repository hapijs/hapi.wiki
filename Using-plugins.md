The purpose of this page is to summarize briefly, the process of adding plugins. One good practice in production is to collect logs to improve one's operation. Here, to add basic logging to the previous code, we add the *good* and *good-console* Hapi plugins.

1) Install the necessary plugins

``` Bash
npm install good --save
npm install good-console --save
```

2) Make the necessary changes to `index.js`

``` Javascript
var Hapi = require('hapi');
var Good = require('good');

var server = new Hapi.Server();
server.connection({ port: 3000 });

server.route({
    method: 'GET',
    path: '/',
    handler: function (request, reply) {
        reply('Hello, world!');
    }
});

server.route({
    method: 'GET',
    path: '/{name}',
    handler: function (request, reply) {
        reply('Hello, ' + encodeURIComponent(request.params.name) + '!');
    }
});

server.register({
    register: Good,
    options: {
        reporters: [{
            reporter: require('good-console'),
            args:[{ log: '*', response: '*' }]
        }]
    }
}, function (err) {
    if (err) {
        throw err; // something bad happened loading the plugin
    }

    server.start(function () {
        server.log('info', 'Server running at: ' + server.info.uri);
    });
});
```

Now when the server is started you'll see:

`140625/143008.751, info, Server running at: http://localhost:3000`

And if we visit http://localhost:3000/ in the browser, you'll see:

`140625/143205.774, request, http://localhost:3000: get / {} 200 (10ms)`

Great! This is just one short example of what plugins are capable of, for more information check out the plugins tutorial.