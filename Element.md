## api

Element:draw(x,y) --Renders the element at a location    
Element:undraw() --Removes the element from the render buffer    
Element.state = {} --The current element state, accessible from outside    
Element.parameters = {} --The current parameters, accessible from outside    
Element.view = {x=0,y=0,w=0,h=0,locked=false}--The current view state, locked should be set by an element    internally, if it's going to change the view table   

## intermediary overview of the element

```lua
function elementFunction(param,state,view)
   return function()
   end
end
```

As you can see, an element is simply 2 nested functions, one returning another
Everything else in an element's lifecycle is handled by helium, and you don't need to immediately worry about

## creating an element

Simply pass the element function in to `helium()`, back you'll get an element factory, which can be used like this:
```lua
local factory = helium(elementFunction)
local elementInstance1 = factory(param,width,height)
```

### The big idea:

The outer function is what accepts the 3 proxy tables, param, state, view, it stores them in a closure for the inner function and all the callbacks created inside it, for easy, consistent access.

#### Proxy tables?

They are a special type of tables in Lua, which allow capturing the setting of fields, Helium leverages this to only render (run the inner function) the element when state changes.

### Nesting elements

Elements can be perfectly nested inside eachother, so you can build complex trees like window - > button - > icon, and they will all update and re-render in unison.

### Outside
The elements aren't just sandboxed inside, there are a few user access intended fields, like Element.parameters, Element.state, Element.view, they are exactly the thing the internal functions get, so change or use them freely.
(e.g. setting some state from outside, or swapping parameters or getting a buttons status)

Read further: State, input, view