# Ints, Float, String

Javascript number/strings.

# Union types

```elm
type Maybe a = Just a | Nothing

just = Just 5
nothing = Nothing
```

in Javascript

```javascript
just === {
  ctor : 'Just',
  _0: 5
};

nothing === { ctor: 'Nothing' };
```

`ctor` is the constructor name used to create the object. Note how it's not qualified - the ctor is `Just`, not `Maybe.Just`. 

If a type constructor takes a parameter, these are stored within `_n` values of the object.

# Records

Javascript objects, no `ctor`

# Functions

Javascript functions.