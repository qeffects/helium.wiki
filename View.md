View is the 'quad'/'viewport' of your element relative to it's parent or the love origin.

it looks like this
```lua
{
   x = 10,
   y = 10,
   w = 100,
   h = 15,
   lock = (optional true/false)
   onChange (optional callback)
}
```
lock is an optional field you can set to prevent the element being moved by subsequent :draw() functions

onChange is an optional callback, you can supply to get called when the viewport changes, either due to you, or resizing