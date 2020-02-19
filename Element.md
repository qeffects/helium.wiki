## intermediary overview of the element

```lua
function element(param,state,view)
   return function()
   end
end
```

As you can see, an element is simply 2 nested functions, one returning another
Everything else in an element's lifecycle is handled by helium, and you don't need to immediately worry about

### The big idea:

The outer function is what accepts the 3 proxy tables, param, state, view, it stores them in a closure for the inner function and all the callbacks created inside it, for easy, consistent access.

#### Proxy tables?

They are a special type of tables in Lua, which allow capturing the setting of fields, Helium leverages this to only render (run the inner function) the element when state changes.

### Nesting elements

Elements can be perfectly nested inside eachother, so you can build complex trees like window - > button - > icon, and they will all update and re-render in unison.

Read further: State, Param, View