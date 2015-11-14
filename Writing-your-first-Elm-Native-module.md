# Boilerplate

Every Native module has some boilerplate attached. Below is an annotated example.

This file should be saved in `src/Native/MyModule.js`

```javascript
// make is a function that takes an instance of the 
// elm runtime 
// returns an object where:
//      keys are names to be accessed in pure Elm
//      values are either functions or values
var make = function make(elm) {
    // If Native isn't already bound on elm, bind it!
    elm.Native = elm.Native || {};
    // then the same for our module
    elm.Native.MyModule = elm.Native.MyModule || {};

    // `values` is where the object returned by make ends up internally
    // return if it's already set, since you only want one definition of 
    // values for speed reasons
    if (elm.Native.MyModule.values) return elm.Native.MyModule.values;

    // return the object of your module's stuff!
    return {};
};

// setup code for MyModule
// Elm.Native.MyModule should be an object with
// a property `make` which is specified above
Elm.Native.MyModule = {};
Elm.Native.MyModule.make = make;
```

You will also need to change `elm-package.json` to be a bit different.

```json
{
    "version": "1.0.0",
    "summary": "",
    "repository": "",
    "license": "MIT",
    "source-directories": [
        "src/"
    ],
    "native-modules": true,
    "dependencies": {
        "elm-lang/core": "2.1.0 <= v < 3.0.0"
    },
    "elm-version": "0.15.1 <= v < 0.16.0"
}

```

notice the `"native-modules": true,` line. Without this, you will not be able to use Native.

# Getting started

Let's make a Native module that allows you to get a random number without needing a seed.

To begin, let's define our Elm code. Below is the file `src/MyModule.elm`

```elm
module MyModule (getRandom) where

-- imports are weird for Native modules
-- You import them as you would normal modules
-- but you can't alias them nor expose stuff from them
import Native.MyModule 

-- this will be our function which gets a random number
-- It will just take a `()`. This is to signify that it 
-- is impure
getRandom : () -> Float
getRandom = Native.MyModule
```

Now, let's actually implement the Native side -

```javascript
var getRandom = function() {
  return Math.random()
};

var make = function make(elm) {
    elm.Native = elm.Native || {};
    elm.Native.MyModule = elm.Native.MyModule || {};

    if (elm.Native.MyModule.values) return elm.Native.MyModule.values;

    return {
        'getRandom': getRandom
    };
};

Elm.Native.MyModule = {};
Elm.Native.MyModule.make = make;
```

Tada! You've just written your first native module.

To see it practice, simply copy the bit below into `src/Main.elm`

```elm
module Main where

import MyModule
import Graphics.Element exposing (show)

main = show <| getRandom ()
```