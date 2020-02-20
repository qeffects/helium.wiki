Less of a tutorial type page, more just thought dump.

Using helium I've noticed I've been using "abstractControllers" and fullscreen "contexts", which are elements meant to contain, position and manage other real elements, like buttons on a main menu, switching to subcontexts etc.

For example: https://github.com/qfluxstudio/main-menu-example/blob/master/menu.lua, as you can see this element is mainly just, callbacks to switch between menus, drawing the active menu.

What this allows of course, is both relative sizing, absolute positioning, stuff like flex boxes is certainly not outside possibility, and [abstraction](https://github.com/qfluxstudio/main-menu-example/blob/master/settings.lua)

But it certainly isn't the only way to do things, I've thought about having stuff in independent .lua files and require'ing that, and using that as a controller, or some sort of game context event system with emitters and subscribers. All of these have drawbacks and boons, I imagine a fully fledged UI might use a combination of all 3.