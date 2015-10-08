A common misconception is that one has to require a common module everywhere it is needed. However, server methods provide a useful way of sharing functions by attaching them to the [server object](https://github.com/hapijs/hapi/wiki/Creating-a-server). Two different methods of doing so can be observed below

``` Javascript 
var add = function (x, y, next) {
  next(null, x + y); // You must use the next callback to return values
}

// Method 1: Passing separate parameters
server.method('add', add, {});

// Method 2: Adding an object instead
server.method({
  name: 'add',
  method: add,
  options: {}
});
```

### Name
The `name` parameter is used to retrieve the method from the sever (by doing `server.methods[name]`). Please note that if you specify `name` with the `.` character, the method is registered as a nested object than a literal string. For example, `server.method('math.add', add, {})` becomes accessible as **server.methods.math.add**

### Function 
The `method` parameter is the function that is called when the method is invoked. It can take any amount of arguments but **must** have a callback as its last parameter. In the code snippet example, `next` is that callback. The callback accepts three parameters: `err`, `result`, and `ttl`. The err parameter is self explanatory. It should be undefined/null while the second argument is the expected result value. The `ttl` argument is used to cache the returned value for a given amount of time. Specifying `0` as the last parameter means, the value will never be cached. 

### Caching
An advantage of Server methods is that they allow one to leverage Hapi's native caching. The default behavior is not to cache. If a valid configuration is passed when registering the method, the return value will be cached and used instead of re-running the method each time. The configuration can look like so: 

``` Javascript
server.method('add', add, {
  cache: {
    // Use this
    expiresIn: 60000,  // Time in ms to keep the item in cache after being created
    // Or this
    expiresAt: '30:22', // MM:HH Notation for a specific time to invalidate the cached item
    staleIn: 30000, // ms to wait before a cached item is marked stale, this must be **less** than expiresIn
    staleTimeout: 10000 // ms to wait for a response before serving a stale value
  }
});
```

More information on caching options can be found in the API Reference, as well as documentation for [catbox](https://github.com/hapijs/catbox#policy)

### Generate a custom key
In addition to the above options, you may also pass a custom function used to generate a key based on the parameters passed to your method. If your method only accepts some combination of string, number, and boolean values hapi will generate a sane key for you. However, if your method accepts an object parameter, you should specify a function that will generate a key similar to the following. Note: Any arguments that are passed to your method are available to the generateKey method, but not the callback.

``` Javascript
var sum = function (array, next) {
    var sum = 0;

    array.forEach(function (item) {
        sum += item;
    });

    next(null, sum);
};

server.method('sum', sum, {
    generateKey: function (array) {
        return array.join(',');
    }
});
```

### Bind

The `bind` option changes the `this` context within the method. While defaulting to the current active context, it can be used for passing in a database client without needing to pass it as a parameter and requiring a custom `generateKey` function, as in: 

``` Javascript
var lookup = function (id, next) {
    // calls myDB.getOne
    this.getOne({ id: id }, function (err, value) {
        next(err, value);
    });
};

server.method('lookup', lookup, { bind: myDB });
```