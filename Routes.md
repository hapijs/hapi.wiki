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

Here, we have made `user` a named parameter. This allows us to use that segment of the path. The parameter `user`, will be stored in the object request.params within the handler. Since we are able to access the value with the property request.params.user, after URI encoding it as to prevent content injection attacks. You may only have one named parameter per segment. That means that `/{filename}.jpg/` is valid while `/{filename}.{ext}/` is not.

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

### Multi-segment parameters
Along with optional path parameters, you can also allow parameters that match multiple segments. In order to do this, we use an asterisk and a number. For example:

``` Javascript
server.route({
    method: 'GET',
    path: '/hello/{user*2}',
    handler: function (request, reply) {
        var userParts = request.params.user.split('/'); // Split the named route into substrings, delimited by '/'
        reply('Hello ' + encodeURIComponent(userParts[0]) + ' ' + encodeURIComponent(userParts[1]) + '!');
    }
});
````

With this configuration, a request to `/hello/john/doe` will reply with the string Hello john doe!. The important thing to note here is that the parameter is a string containing the / character. That's why we did a split on that character to get the two separate parts. The number after the asterisk represents how many path segments should be assigned to the parameter. You can also omit the number entirely, and the parameter will match any number of segments available. Like the optional parameters, a wildcard parameter (for example /{files*}) may only appear as the last parameter in your path.

When determining what handler to use for a particular request, hapi searches paths in order from most specific to least specific. That means if you have two routes, one with the path /filename.jpg and a second route /filename.{ext} a request to /filename.jpg will match the first route, and not the second. This also means that a route with the path /{files*} will be the last route tested, and will only match if all other routes fail.

## Handlers
Handler functions accept two parameters, `request`, and `reply`. 

### Request
The request parameter is an object with details about the users request. This information consists, of parameters, payloads, authentication information, headers, among other things. Doing a simple `console.log()` call can show you the information within the request object. Full documentation on what the object contains can also be found in the API Reference. 

### Reply
The reply parameter is the method that is used to respond to the request. As you may have noticed in previous examples, if you wish to respond with a payload, you simply pass the payload as a parameter to `reply`. The payload can be a string, a buffer, a strem, or a JSON serialized object. `reply` can be chained with other methods to alter the response prior to being sent. For example, `reply('created').code(201)` will send the payload containing the string, `created`. The payload here, will also consist of the status code of 201 (default being 200). Additionally, headers, content types, content length, and other things can be altered. Please refer to the API reference for the details. 

## Config
While the aforementioned three elements are essential to each routes, `config` paramter can also be added to each route. This parameter is used to specify things like validation, authentication, prerequisites, payload processing, and caching options. An example of using config is shown below but you should refer to the API reference for the details. 

``` Javascript
server.route({
    method: 'GET',
    path: '/hello/{user?}',
    handler: function (request, reply) {
        var user = request.params.user ? encodeURIComponent(request.params.user) : 'stranger';
        reply('Hello ' + request.params.user + '!');
    },
    config: {
        description: 'Say hello!',
        notes: 'The user parameter defaults to \'stranger\' if unspecified',
        tags: ['api', 'greeting']
    }
});
```

In terms of functionality nothing has changed in the example below. However, some Hapi plugins - as in the case of `[lout](https://github.com/hapijs/lout)` - can use this information. lout uses the config information to generate documentation for your API. The metadata is associated with the route, and becomes available for inspection or display later. 