# Pre-warning

Write as much as your code as possible in Elm. Elm is safe. Javascript, and therefore Native, is not. Introducing Native code can make your application much harder to debug and rely on. One of the things we love about Elm is that if it compiles, we're pretty sure we won't get runtime errors. Native modules can and will introduce runtime errors. 

Make sure to read [this](https://github.com/NoRedInk/take-home/wiki/Writing-Native#should-i-be-writing-native) first.

See [this](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!searchin/elm-dev/kernel%7Csort:relevance/elm-dev/bAHD_8PbgKE/X-z67wTdCAAJ) for updated info for 0.18 onwards.

# Boilerplate

Follow the example [here](https://github.com/NoRedInk/take-home/wiki/Writing-your-first-Elm-Native-module)

# Getting started

Let's make a Native module that allows you to get a random number without needing a seed.

To begin, let's define our Elm code. Below is the file `src/MyModule.elm`

```elm
module MyModule (getRandom) where

-- this will be our function which returns a random number
getRandom : Task x Float
getRandom = Native.MyModule.getRandom
```

Now, let's actually implement the Native side -

```javascript
var getRandom = function(Task){
  return function() {
    return Task.asyncFunction(function(callback){
      return callback(Task.succeed(Math.getRandom()));
    });
  };
};

var make = function make(elm) {
    elm.Native = elm.Native || {};
    elm.Native.MyModule = elm.Native.MyModule || {};

    if (elm.Native.MyModule.values) return elm.Native.MyModule.values;

    var Task = Elm.Native.Task.make(elm);

    return {
        'getRandom': getRandom(Task)
    };
};

Elm.Native.MyModule = {};
Elm.Native.MyModule.make = make;
```