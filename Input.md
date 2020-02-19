## helium.input

`helium.input(inputType, callback, x, y, w, h)`

 the x,y,w,h are optional, if absent the subscription is for the whole element viewport   
`helium.newWindow(x,y,w,h)`

The Input module is the main intended way of using/catching user input, it's all callback based, there are 2 types of input subscriptions: Basic, Advanced


**the basic events**, named after the ones in love, will pass in the same arguments as the love event handlers will, these are one-off events, that simply execute the callback if it falls within the subscription area.

**the advanced events**, are essentially an abstraction layer, to make dragging and clicking and hovering simpler, they all have an optional callback within a callback convention like this

```lua
function(x,y)
	doSomething()
	return function(x,y)
		doSomethingElse()
	end
end
```


so you could subscribe to the 'clicked' event, change `state.clicked` to true, and in the second function change it back to false


**Relative vs absolute sizing**
When you subscribe to an element, you can chose how the subscription is sized,
`x,y,w,h` all support this format of 0-1 = 0-100%, and 1-inf = 1px - infpx
Now, where this might matter is in dynamically sized elements, say a window

My reccomendation from experience:
Stick to relative sizing for the subscriptions inside elements, and encapsulate all 
subscriptions inside independent elements (so say you have a window, encapsulate the taskbar, close buttons etc)

**Windowing**
`helium.input.newWindow(x,y,w,h)`
Say you need multiple layers of inputs in your UI, use this command to create a 'backdrop' for your modal element
x,y work the same as subscriptions
One thing to be careful about is, that as long as this element exists, it will block that region of screen from inputs,
So use **state.onFirstDraw** and **state.onDestroy**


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