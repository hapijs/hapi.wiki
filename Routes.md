A route is composed of three basic elements: path, method, and a handler. These elements are passed to the server as an object like shown below. 

``` Javascript
server.route({
    method: 'GET',  // Get request
    path: '/',   // Sent to "localhost:PORT/"
    handler: function (request, reply) {  // Handler function that replies with 'Hello!' 
        reply('Hello!');
    }
});
```

## Methods
The sample code below responds to a `POST` or `PUT` request to `/` with a string `Request received, captain!`. In the method option, one can pass in one or more valid HTTP methods. Multiple methods can be passed in via Arrays; if same hanlder function applies to multiple HTTP methods. 

``` Javascript
// This route is for both PUT AND POST requests to route: /
server.route({
    method: ['PUT', 'POST'],  // Use array to add multiple methods
    path: '/',
    handler: function (request, reply) {
        reply('Request received, captain!');
    }
});
```

## Path
The path element can be a string. Named parameters can be added to the path string via encapsulating names within `{}`. Name parameters allow us to use information from paths into the handler functions like shown below. 

``` Javascript
server.route({
    method: 'GET',
    path: '/hello/{user}',
    handler: function (request, reply) {
        reply('Hello ' + encodeURIComponent(request.params.user) + '!');
    }
});
```

Here, we have made `user` a named parameter. This allows us to use that segment of the path. The parameter `user`, will be stored in the object request.params within the handler. Since we are able to access the value with the property request.params.user, after URI encoding it as to prevent content injection attacks.

### Optional parameters
Parameters can be made optional by appending a `?` into their name. Consequently, one must modify the handler. 

``` Javascript
server.route({
    method: 'GET',
    path: '/hello/{user?}',
    handler: function (request, reply) {
        var user = request.params.user ? encodeURIComponent(request.params.user) : 'Stranger';
        reply('Hello ' + user + '!');
    }
});
```

This allows us to greet a user with their name if they provide it, or as a "stranger". It is important to note however, that an optional parameter can only be the *last* parameter in a path. This is means that `/{one?}/{two}/` is an invalid path. 