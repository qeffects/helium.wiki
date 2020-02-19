## Getting started:
Load helium with `local helium = require 'helium'`

The basic structure for an element is:

```lua
return function(param,state,view)
	--Setup zone
	return function()
		--Rendering zone
	end
end
```

That's it, it's now a correct helium element

So lets make a simple button!

```lua
local input = require "helium.core.input" 

local button = function(param,state,view)
	--Press state
	state.pressed = false
	--The callback for the input subscription
	local callback = function() state.pressed = true end
	--The actual input subscription 
	input('clicked', callback)
		
	return function()
		if state.pressed then
			love.graphics.setColor(0.3,0.3,0.9)
		else
			love.graphics.setColor(0.3,0.3,0.5)
		end
		love.graphics.rectangle('fill', 0, 0, view.w, view.h)
	end
end

local helium = require('helium')
local buttonFactory = helium(button)
local button = buttonFactory({}, 200, 100)
button:draw(10,10)
```

put this in to your main love

![alt text](https://i.imgur.com/polli7q.jpg "Before")
![alt text](https://i.imgur.com/VGql2He.jpg "After")

Now theres a lot to explain, but its fairly simple, so lets take it by chunks
Here we import the input module of Helium, so that we can later subscribe to an event:
```lua
local input = require "helium.core.input" 
```

Here we create a state field called pressed, think of state as a helium elements self 
It works like a regular table, with the caveat that you shouldnt overwrite it directly like state = {}
```lua
state.pressed = false
```


Then we overwrite that state.pressed inside a callback which will be called every time our button is pressed
```lua	
local callback = function() state.pressed = true end
```


This is the new shorthand subscription model, where you only need to specify type and callback, for it to cover the whole element
```lua
input('clicked',callback)
```

Is the rendering code, it works more or less like a mini window of a love.draw()
```lua
return function()
	if state.pressed then
		love.graphics.setColor(0.3,0.3,0.9)
	else
		love.graphics.setColor(0.3,0.3,0.5)
	end
	love.graphics.rectangle('fill', 0, 0, view.w, view.h)
	love.graphics.setColor(1,1,1)
	love.graphics.printf("Pressed? "..tostring(state.pressed),0,view.h/2-5,view.w,'center')
end
```

Further reading:
[Element](https://github.com/qfluxstudio/helium/wiki/Element),
[State](https://github.com/qfluxstudio/helium/wiki/State-&-newProxy),
[View](https://github.com/qfluxstudio/helium/wiki/View),
[Input](https://github.com/qfluxstudio/helium/wiki/Input),
[Lifecycle](https://github.com/qfluxstudio/helium/wiki/Element-Lifecycle),