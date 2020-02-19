## All the user intended interfaces, classes and methods
### User endpoints
```lua
helium(function)->ElementFactory --Calling the library directly with a function will create a new factory

helium.input(subType,callback,starton,x,y,w,h) -- The new, preffered way of creating a subscription, if no x,y,w,h provided will cover whole element

helium.input.newWindow(x, y, w, h) --Creates an input block (nothing behind will be triggered)

helium.input.subscribe(x, y, w, h, subType, callback, startOn) --Old input method
        subType -- Subscription type
        callback -- Subscription callback on event
        startOn -- a bool to disable a subscription by default
```


### Classes
#### Element
```lua
Element:draw(x,y) --Renders the element at a location
Element:undraw() --Removes the element from the render buffer
Element.state = {} --The current element state, accessible from outside
Element.parameters = {} --The current parameters, accessible from outside
Element.view = {x=0,y=0,w=0,h=0,locked=false}--The current view state, locked should be set by an element internally, if it's going to change the view table.
```

#### Subscription
```lua
Subscription:on() --Turns an inactive subscription on
Subscription:off() --Turns an active subscription off
```

#### Misc
```lua
ElementFactory(param, w, h) -> Element--Available either by calling helium directly or through HeliumLoader
helium.element.newProxy({}) --Creates a new proxy table, that's tracked by the current element (changes inside will trigger a rerender)
HeliumLoader(filepath) -> ElementFactory--Global
```


#### Subscription Types: 
```lua
Advanced:
    "clicked" --Gets called whenever the subscribed area is pressed, with an optional return callback
	"dragged" --Gets called whenever the subscribed area is dragged, with an optional 'finish' callback
	"hover" --Gets called whenever a mouse enters the element
Basic events:
    "mousepressed" --Gets called whenever the subscribed area gets pressed
    "mousereleased" --Gets called whenever mouse is released in the subscription area
    "mousepressed_outside" --This type gets called when mouse is pressed outside the subscription area
	"mousereleased_outside" --This type gets called when mouse is released outside the sub area
	"keypressed" --Basic keyboard input
```