Native is dangerous. It can introduce runtime exceptions into your code. For that reason, we have a set of best practices when writing Native code.


# Safety 

## Defensive programming


### Use the least abstract type signature possible

Input types from Elm are compile-time checked, outputs from Native code is not. As a rule, always make sure that your function will return the same type for a given object.

The following function is fine, as the Elm code guarantees that the function will only receive an int.

```javascript
var add = function(n){
  return n + n;
}; 
```

```elm
add : Int -> Int
```

The following function is not

```elm
add : a -> a
```

It will work fine for `Int`, `String`, `Float`, etc. But as soon as it's given any other type for which there is no `+` defined in Javascript, it will crash.

```elm

-- this will work fine
four = add 2

-- this too
nana = add "na"

-- this will kill the type system at _runtime_
oops = add Nothing

```

### Kill null errors before they become errors

The following function is not okay

```javascript
var select = function(query) {
  return document.querySelector(query);
};
```

```elm
select : String -> Node
```

The problem comes from the fact that `document.querySelector` returns null when it fails to find anything. Elm won't complain, as the Elm code will wrap the `null` with the type `Node`. The problem will come when you then try to use a `Node` in another function. You will get a `null` error.

```elm

-- no error here
nullNode : Node
nullNode = select "doesntexist"

-- this will die, and introduce a runtime exception
-- causing the runtime to die
content = getAttribute "content" nullNode

```

Instead, check for `null` and return a maybe.

```javascript
var select = function(query) {
  var node = document.querySelector(query);
  if (node === null) return Maybe.Nothing;

  return Maybe.Just(node);
};
```

```elm
select : String -> Maybe Node
```

# Conventions

## Denote impure functions with `()`

There's no real way outside of `Tasks` to signify when a function is impure in Elm. Using units `()` to signify when a function should run and do something with a side effect allows people to easily identify side effects. There are two main benefits of this approach. Firstly, it prevents the storage of multiple items in `Task`s when the operations aren't `async`. Secondly, it prevents things being used as a value - it forces a reevaluation each time.

```javascript
var activeElement = function activeElement() {
    return function(){
        return document.activeElement;
    };
};
```

```elm
activeElement : () -> QueryNode
activeElement =
    Native.Query.activeElement
```

## Always import Native modules last

Don't do

```elm
import Native.MyNative
import MyOther
```

do 

```elm
import MyOther
import Native.MyNative
```

The reason here is that occasionally, in some cases, if you use the incorrect import order, it will cause Elm to crash at runtime (albeit in a vocal way)