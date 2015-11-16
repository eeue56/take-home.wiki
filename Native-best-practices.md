Native is dangerous. It can introduce runtime exceptions into your code. For that reason, we have a set of best practices when writing Native code.


# Safety 

## Defensive programming

As a rule, always make sure that your function will succeed for a given object. Input types from Elm are compile-time checked, outputs from Native code is not.

The following function is fine, as the Elm code guarantees that the function will only receive an int.

```javascript
var add = function(n){
  return n * n;
}; 
```

```elm
add : Int -> Int
```

The following function is not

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

-- this is die, and introduce a runtime exception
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