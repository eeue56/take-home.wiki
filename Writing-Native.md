# What is Elm Native

Javascript! Straight up Javascript, wrapped in a framework. It's not type checked, it runs on a Javascript engine just like JQuery.

There can be considered two parts to Elm:

- Elm.Native
    - Native code, written by humans!
    - Follows a standard structure
    - N.B: must have `"native-modules": true` in `elm-package.json` for it to be included
- Elm
    - Generated code, compiled from code written in Elm the language

This can be broken down further, into

- The Elm runtime
    - Provided by the `core` library for elm
    - Contains a standard set of modules which are included in every Elm project
    - Also provides bootstrapping and setup for the framework
- Elm modules
    - Anything that isn't part of `core`

Note that Elm modules could have native extensions that overwrite `core` libraries. This is how some meta-programming in Elm is achievable.

# Running non-graphical Elm projects

There are three ways of running Elm apps:

- Elm.fullscreen
- Elm.embed
- Elm.worker

`Elm.fullscreen` and `Elm.embed` will run an Elm application in a given DOM element. `Elm.worker` will create a headless instance of an Elm application.

```elm
Elm.fullscreen = function(module, args)
{
    return init(Display.FULLSCREEN, container, module, args || {});
};

Elm.embed = function(module, container, args)
{
    var tag = container.tagName;
    if (tag !== 'DIV')
    {
        throw new Error('Elm.node must be given a DIV, not a ' + tag + '.');
    }
    return init(Display.COMPONENT, container, module, args || {});
};

Elm.worker = function(module, args)
{
    return init(Display.NONE, {}, module, args || {});
};
```

In Elm, the `main` function is special. It is hardcoded to look for either the `Core`'s `Graphics` modules, or `VirtualDom` from evancz's `virtual-dom` implementation, which is most commonly used with `elm-html`.

```elm

var signalGraph = Module.main;

// make sure the signal graph is actually a signal & extract the visual model
if (!('notify' in signalGraph))
{
    signalGraph = Elm.Signal.make(elm).constant(signalGraph);
}
var initialScene = signalGraph.value;

// Figure out what the render functions should be
var render;
var update;
if (initialScene.props)
{
    var Element = Elm.Native.Graphics.Element.make(elm);
    render = Element.render;
    update = Element.updateAndReplace;
}
else
{
    var VirtualDom = Elm.Native.VirtualDom.make(elm);
    render = VirtualDom.render;
    update = VirtualDom.updateAndReplace;
}
```

 This means that you can only run Elm applications through `Elm.embed`/`Elm.fullscreen`, as the call to initGraphics is what runs the `main` function - 

 ```elm
if (display !== Display.NONE)
{
    var graphicsNode = initGraphics(elm, Module);
}
```

Fortunately, when Elm is run through a worker, ports still work!

```javascript

function addReceivers(ports)
{
    if ('title' in ports)
    {
        if (typeof ports.title === 'string')
        {
            document.title = ports.title;
        }
        else
        {
            ports.title.subscribe(function(v) { document.title = v; });
        }
    }
    if ('redirect' in ports)
    {
        ports.redirect.subscribe(function(v) {
            if (v.length > 0)
            {
                window.location = v;
            }
        });
    }
}
addReceivers(elm.ports);
```

which means that whenever we want to run code on startup, we simply make an outgoing port which trigger something else. 

## Running the Elm runtime

In order to actually run anything, the Elm runtime needs to be called. It's trivial to do this - simply append `Elm.worker(Elm.Main);` to `elm.js`, where `Elm.Main` is the name of your application file containing the ports


## Other ways

If you really wanted to, you could create a `document` global object, then create an Elm application like so

```javascript

var host = {
    tagName: 'div'
};

Elm.embed(Elm.Main, host);

```

You would then need to implement a Native module expanding on `Elm.Native.VirtualDom`, providing two core functions - `render` and `updateAndReplace`. Note that these could be overwritten by your module very easily. 

#### VirtualDom spec

These functions are pretty losely defined, but the general gist:

- render should take some model (referred to as "scene") and return a "node"
- updateAndReplace should return a "node"
- update should take a node, current "scene" and next "scene", and return a node

Sound familiar, right? 

```javascript
function updateAndReplace(node, curr, next)
{
    var newNode = update(node, curr, next);
    if (newNode !== node)
    {
        node.parentNode.replaceChild(newNode, node);
    }
    return newNode;
}
```

```javascript
function render(model)
{
    update(div, model, model);
    return div;
}
```

```javascript

function update(node, curr, next){
    return node;
}
```

This would allow you to model your application by having the Elm code look something like

```elm
-- MyApp has native extensions
-- which implement Elm.Native.VirtualDom
-- along with the required functions
import MyApp

-- may need a helper here like from meta-elm
-- for "converting" the type of objs at runtime
-- while allowing the type checker to sleep easy
main = MyApp.run
```