State is the arbitrary table, which you should use inside your element, for counters, click trackers, hover, animations.

Every time a field is set/updated it will trigger a re-render. Smart!

**helium.element.newProxy({})** shares many similarities with state, if you call this function inside your element, you can get another tracking table, which could be useful if you are limited by nested tables.

```lua
state.field = 'something'
```

State also has 3 optional callbacks you can define:

```lua
state.onUpdate = function() end

state.onFirstDraw = function() end

state.onDestroy = function() end
```

Read more about these callbacks in the life cycle page